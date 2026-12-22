---
layout: post
title: "Do I Really Need an Agent Workflow? I Already Have async/await"
date: 2026-12-22
published: true
sitemap: true
tags: [ai-agents, durable-task, workflows, software-design, durable-task-scheduler, durable-task-sdk, durable-execution]
description: "When agent coordination earns a graph abstraction, when durable C# is enough, and why the execution provider changes the answer."
---

Suppose I'm building an agentic system that generates documents using a researcher, a writer and a reviewer. The researcher gathers material, the writer turns it into a document, and the reviewer sends it back if it isn't good enough. The process stops when the reviewer approves or after at most three writing and review rounds.

I can already express this sequence in C#: call the researcher, pass its result to the writer, and repeat the writing and review steps in a loop when changes are needed. Making those methods call agents doesn't, by itself, require a different way of coordinating them.

For durable execution, I have two programming models to choose from. I can write an orchestration directly with the Durable Task .NET SDK, calling Durable Agents and coordinating them with familiar C# control flow. Or I can build a graph-based workflow with Microsoft Agent Framework (MAF) and run it through its Durable Extension. Both use Durable Task for durable execution.

So which one should I use? Does it even matter, or am I just expressing the same process in two different ways? I'll start with this document-generation example, then look at what changes when agents need to hand work to one another and wait for a customer's reply.

I reran the comparison on December 22, 2026 with MAF Workflows 1.29.0, Durable extension 1.16.1, Durable Task SDK 1.28.0 and .NET SDK 10.0.405. The project also references Microsoft.Extensions.Hosting 11.0.1 and targets `net10.0`. Those were the current public stable direct-package versions when checked; the project and lock file pin the tested set.

## Start with a simple orchestration

If this document must survive a worker crash, ordinary `async/await` isn't enough. Its continuations live in the process. I can write the method as a Durable Task orchestration instead, where durable activities, agent entities, external waits and timers participate in recorded history and replay. I still write C#, but I don't put arbitrary model calls or HTTP/database I/O on the replaying orchestration thread. Those go behind the activity or agent boundary, under the [replay constraints](https://learn.microsoft.com/en-us/azure/durable-task/common/durable-task-code-constraints).

Here is that typed orchestration from [Native.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Native.cs). `RunAsync` receives a `DocumentRequest` with a topic as its input parameter. `ReviewDraft` holds the research, draft, round and feedback; the orchestration owns that state, not the model. All the snippets in this post come from the runnable [comparison project](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/README.md):

```csharp
public sealed class NativeReviewOrchestrator : TaskOrchestrator<DocumentRequest, ReviewDraft>
{
    public override async Task<ReviewDraft> RunAsync(TaskOrchestrationContext context, DocumentRequest request)
    {
        if (request is null) throw new ArgumentException("Missing review input");
        if (string.IsNullOrWhiteSpace(request.Topic)) throw new ArgumentException("A document topic is required.");
        var researcher = context.GetAgent("Researcher");
        var writer = context.GetAgent("Writer");
        var reviewer = context.GetAgent("Reviewer");
        // Create each durable session once and reuse it across review rounds.
        var researchSession = await researcher.CreateSessionAsync();
        var writingSession = await writer.CreateSessionAsync();
        var reviewSession = await reviewer.CreateSessionAsync();
        var research = await researcher.RunAsync($"Research a document about {request.Topic}.", researchSession);
        var state = new ReviewDraft(request.Topic, Research: research.Text);
        for (int round = 1; round <= 3; round++)
        {
            var draft = await writer.RunAsync(
                $"Write a document about {state.Topic}.\nResearch: {state.Research}\nPrevious draft: {state.Draft}\nFeedback: {state.Feedback}", writingSession);
            var review = await reviewer.RunAsync<ReviewDecision>(
                $"Review this document about {state.Topic}. Return JSON with approved (boolean) and feedback (nonempty string).\nDraft: {draft.Text}", reviewSession, JsonSerializerOptions.Web);
            // Only the review decision is structured; malformed or incomplete results fail.
            var decision = review.Result ?? throw new InvalidOperationException("Missing review decision.");
            if (string.IsNullOrWhiteSpace(decision.Feedback)) throw new InvalidOperationException("Review feedback is required.");
            state = state with { Round = round, Draft = draft.Text, Approved = decision.Approved, Feedback = decision.Feedback };
            if (state.Approved) return state;
        }
        return state; // Not approved at the cap is returned explicitly, never called approval.
    }
}
```

Research and writing are ordinary prompts in, text out. On a revision, the writer receives the original topic and research, the previous draft and the reviewer's feedback. The loop counts the rounds and stops at three, even if the reviewer never approves.

The reviewer is different: I need a decision I can branch on, not just a paragraph. The installed Durable Agent API supports `RunAsync<ReviewDecision>` and its response's `.Result`; the graph uses the corresponding agent API. That small record contains only `Approved` and `Feedback`, both marked `[JsonRequired]` in [Domain.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Domain.cs). Missing or malformed data fails, and I reject empty feedback. This is an agent response contract, not a requirement to serialize prompts or the whole draft. Durable Task still handles its own persistence serialization.

Now replace that loop with the graph in [Graphs.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Graphs.cs):

```csharp
public static Workflow Review()
{
    var research = new DocumentResearchStep();
    var writer = new DocumentWritingStep();
    var reviewer = new DocumentReviewStep();
    var finish = new Step<ReviewDraft, ReviewDraft>("ReviewFinish", x => x);
    return new WorkflowBuilder(research).WithName("ReviewGraph")
        .AddEdge(research, writer).AddEdge(writer, reviewer)
        .AddEdge<ReviewDraft>(reviewer, writer, x => x is not null && Scenarios.ContinueReview(x))
        .AddEdge<ReviewDraft>(reviewer, finish, x => x is not null && Scenarios.FinishReview(x))
        .WithOutputFrom(finish).Build();
}
```

The arrows moved into `AddEdge`. The repeat condition moved onto the edge back to the writer, and returning the result now needs a finish node. The typed executors carry the same document state, while their agent calls use the same prompts and review decision:

```csharp
public sealed class DocumentResearchStep() : Executor<DocumentRequest, ReviewDraft>("ReviewResearch")
{
    private readonly Microsoft.Agents.AI.AIAgent _agent = ScriptedAgents.DocumentAgent("Researcher");
    public override async ValueTask<ReviewDraft> HandleAsync(DocumentRequest request, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        if (request is null) throw new ArgumentException("Missing review input");
        if (string.IsNullOrWhiteSpace(request.Topic)) throw new ArgumentException("A document topic is required.");
        var research = await _agent.RunAsync($"Research a document about {request.Topic}.", cancellationToken: cancellationToken);
        return new(request.Topic, Research: research.Text);
    }
}

public sealed class DocumentWritingStep() : Executor<ReviewDraft, ReviewDraft>("ReviewWrite")
{
    private readonly Microsoft.Agents.AI.AIAgent _agent = ScriptedAgents.DocumentAgent("Writer");
    public override async ValueTask<ReviewDraft> HandleAsync(ReviewDraft message, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        var draft = await _agent.RunAsync(
            $"Write a document about {message.Topic}.\nResearch: {message.Research}\nPrevious draft: {message.Draft}\nFeedback: {message.Feedback}", cancellationToken: cancellationToken);
        return message with { Round = message.Round + 1, Draft = draft.Text };
    }
}

public sealed class DocumentReviewStep() : Executor<ReviewDraft, ReviewDraft>("ReviewCheck")
{
    private readonly Microsoft.Agents.AI.AIAgent _agent = ScriptedAgents.DocumentAgent("Reviewer");
    public override async ValueTask<ReviewDraft> HandleAsync(ReviewDraft message, IWorkflowContext context, CancellationToken cancellationToken = default)
    {
        var review = await _agent.RunAsync<ReviewDecision>(
            $"Review this document about {message.Topic}. Return JSON with approved (boolean) and feedback (nonempty string).\nDraft: {message.Draft}",
            serializerOptions: JsonSerializerOptions.Web, cancellationToken: cancellationToken);
        var decision = review.Result ?? throw new InvalidOperationException("Missing review decision.");
        if (string.IsNullOrWhiteSpace(decision.Feedback)) throw new InvalidOperationException("Review feedback is required.");
        return message with { Approved = decision.Approved, Feedback = decision.Feedback };
    }
}
```

Both versions returned the same business outcomes for first-round approval, third-round approval, no approval and approval that would arrive too late. Their offline model fixtures also verified topic/research propagation, feedback reaching revisions and invalid review results failing rather than approving. These are real agent calls through the runtimes, with scripted inference rather than a live model. With the durable provider, each custom graph executor calls a local agent inside an activity. The direct method uses Durable Agents backed by durable entities and reuses their sessions. The results agree; the session lifetime and persistence boundaries aren't identical.

For this document generator, I would keep the method. Both versions now use the same straightforward agent I/O. The graph hasn't removed the review policy; it has moved a readable loop into edges, executor types and message contracts.

Those types could earn their place if the same writer and reviewer were independently composed into several applications. Right now I have one bounded pipeline. I don't need an abstraction to rescue me from a bounded loop.

---

## Now let Technical discover a billing problem

Let's build the support example a requirement at a time. This is an illustrative request, not a transcript from a real customer.

The first version is easy. Triage classifies the request. A `switch` sends service errors to Technical and charge questions to Billing. The selected specialist answers, and the request is complete. I would not introduce a handoff framework for that.

Then Technical investigates and also discovers a duplicate charge. The initial classification was useful, but it can't decide the whole interaction anymore. Technical needs to transfer to Billing based on what it learned.

I could have Technical return a `SupportDecision` with an action and target. My loop validates that target, changes the active specialist and calls Billing. But Billing needs to know what Technical found. Passing only the original question loses the investigation; passing only the last answer may lose why the customer contacted support.

Now Billing asks Refund to assess eligibility. I have a conversation shared across several agents, a current speaker, and a policy for who may transfer to whom. The policy still belongs to me. An agent can choose among the edges I allow, not grant itself access to any specialist it names.

### Refund needs an answer tomorrow

Refund can't finish without the customer ID. The customer leaves and comes back tomorrow. When that reply arrives, I want Refund to continue with the duplicate-charge context, not Triage to classify the same request again.

This is where I have two jobs, not one. I must remember which specialist is active and what the conversation contains. I must also durably wait for an external reply, admit it through an authenticated endpoint, correlate it with the right request and decide when the wait expires.

Here is a direct implementation of the coordination part in [Native.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Native.cs):

```csharp
public static async Task<SupportResult> Support(TaskOrchestrationContext context)
{
    var state = context.GetInput<SupportState>() ?? new SupportState();
    if (state.MaxTurns is < 1 or > 8) throw new ArgumentException("Support budget must be between 1 and 8.");
    List<string> transcript = state.Transcript?.ToList() ?? ["Customer: My service has an error and I was charged twice."];
    Dictionary<string, AgentSession> sessions = [];
    for (int turn = 0; turn < state.MaxTurns; turn++)
    {
        var agent = context.GetAgent(state.Active);
        if (!sessions.TryGetValue(state.Active, out var session))
            sessions[state.Active] = session = await agent.CreateSessionAsync();
        var decision = await Invoke<SupportState, SupportDecision>(agent, session,
            state with { Transcript = transcript.TakeLast(12).ToArray(), Turns = turn });
        transcript.Add($"{state.Active}: {decision.Message}");
        switch (decision.Action)
        {
            case "Handoff":
                Scenarios.ValidateHandoff(state.Active, decision.Target);
                state = state with { Active = decision.Target };
                break;
            case "NeedInfo":
                context.SetCustomStatus(new { NeedCustomerInfo = true, Active = state.Active });
                var reply = await context.WaitForExternalEvent<CustomerInfo>("customer-info", TimeSpan.FromDays(2));
                if (string.IsNullOrWhiteSpace(reply.CustomerId) || reply.CustomerId.Length > 100)
                    throw new ArgumentException("A bounded customer ID is required.");
                transcript.Add($"Customer: {reply.CustomerId}");
                state = state with { CustomerId = reply.CustomerId };
                context.SetCustomStatus(null);
                break;
            case "Complete":
                return new("Complete", state.CustomerId, transcript.ToArray(), turn + 1);
            default:
                throw new InvalidOperationException($"Unknown action: {decision.Action}");
        }
    }
    return new("BudgetExceeded", state.CustomerId, transcript.ToArray(), state.MaxTurns);
}
```

The allowed transfers live in [Domain.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Domain.cs):

```csharp
public static void ValidateHandoff(string from, string to)
{
    if ((from, to) is not (("Triage", "Technical") or ("Technical", "Billing") or ("Billing", "Refund")))
        throw new InvalidOperationException($"Disallowed handoff: {from} -> {to}");
}
```

Follow the `NeedInfo` branch. `state.Active` stays Refund. The reply is appended to the transcript, the ID goes into state, and the next iteration calls Refund again. The two-day external-event wait is durable; it doesn't depend on keeping this worker alive overnight.

That path completed Triage → Technical → Billing → Refund and continued after the information wait. It also rejected a disallowed transfer and returned `BudgetExceeded` when the total turn budget ran out. The direct implementation is perfectly reasonable if this is the protocol I want to own.

It is also worth being honest about what I now own: the decision schema, transfer validation, session lookup, active-agent state, transcript propagation and overall termination. Adding a fifth specialist doesn't automatically make this a custom engine. Maintaining a general tool-driven conversation protocol across many applications would be a different commitment.

And this sample isn't the missing customer endpoint. Taking the last twelve messages is a teaching bound, not production token compaction. Checking the ID's length doesn't authenticate the customer. Correlation, stale or duplicate replies, access rules, retention and context limits still need application code.

### What if the transfer is an agent tool?

The MAF handoff builder offers a different protocol. Instead of my `SupportDecision` record, agents get handoff tools generated from the allowed topology. Here are the construction lines from [Handoffs.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Handoffs.cs):

```csharp
var triage = Agent("Triage", "Technical");
var technical = Agent("Technical", "Billing");
var billing = Agent("Billing", "Refund");
var refund = Agent("Refund", null);
return AgentWorkflowBuilder.CreateHandoffBuilderWith(triage)
    .WithName("SupportHandoff")
    .WithHandoff(triage, technical, "Investigate service errors")
    .WithHandoff(technical, billing, "Investigate duplicate charges")
    .WithHandoff(billing, refund, "Assess refund eligibility")
    .EnableReturnToPrevious()
    .WithTerminationCondition(messages => messages.Any(m => m.Text.Contains("ASSESSMENT_COMPLETE")))
    .Build();
```

Now the framework creates and processes the transfer tools, tracks the active and previous specialists, and carries their shared conversation. It handles the tool messages and responses that go with a handoff. That is the machinery I no longer need to build if I choose this protocol. It isn't just the removal of a `switch`.

In-process, the four specialists ran, and Refund received both the original duplicate-charge context and the customer ID on the next user turn. An unoffered transfer didn't invoke Refund. The [builder](https://github.com/microsoft/agent-framework/blob/924a6e50ec0336f3c965ee8b1151c54085888b6e/dotnet/src/Microsoft.Agents.AI.Workflows/HandoffWorkflowBuilder.cs) and [executor](https://github.com/microsoft/agent-framework/blob/924a6e50ec0336f3c965ee8b1151c54085888b6e/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/HandoffAgentExecutor.cs) show that machinery in the MAF 1.28.0 source snapshot used for my original investigation. Those historical implementation links are not the source revision of the newer packages tested here.

If you've used TPL Dataflow, the distinction should feel familiar. Calling a method means I await its result and decide what to call next. Linking typed blocks means I give the runtime rules for propagating messages and let it decide when a block is ready. Agent Framework has its own protocols, including these handoff tools, but that shift in coordination ownership is similar. TPL Dataflow itself doesn't supply durability, and neither does merely drawing an agent graph. The execution provider matters.

There are responsibilities I don't want to mistake for handoff mechanics. The example assesses a refund; it has no tool that pays one. Retaining the conversation doesn't authorize the customer or the refund. The `Contains("ASSESSMENT_COMPLETE")` condition recognizes a known scripted marker, not a production business result. And the autonomous continuation counter is per agent, not a global anti-cycle limit. My direct loop has a total budget; I still need an application-wide bound with the builder.

### Can Refund actually come back tomorrow?

This is the requirement that stops me from choosing the builder based on the in-process run alone.

Starting the handoff through the direct durable `IWorkflowClient.RunAsync` completed after `HandoffStart`, with empty output and no agent calls. String input and a chat-message list behaved the same way. The [start executor](https://github.com/microsoft/agent-framework/blob/924a6e50ec0336f3c965ee8b1151c54085888b6e/dotnet/src/Microsoft.Agents.AI.Workflows/Specialized/HandoffStartExecutor.cs) in that original source snapshot buffers messages until a `TurnToken` drives the chat turn. General in-process `RunAsync` supplies that driver; the tested durable client doesn't inject it or expose the general message-sending interface. Without the token, an open local stream buffers too.

So this isn't “durable handoffs are impossible.” It's a specific protocol gap in that client path. I reproduced it with extension 1.16.1, MAF 1.29.0 and Durable Task SDK 1.28.0. My November investigation also observed it with extension 1.16.0 / MAF 1.28.0 and with that extension source's MAF 1.23.0 / SDK 1.26.0 combination.

The public workflow-as-agent path gave a more complicated answer in the fresh run too. The opt-in [hosted diagnostic](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/HostedHandoffDiagnostic.cs) uses `AsAIAgent(includeWorkflowOutputsInResponse: true)` and registers the result as a Durable Agent. After an independent local handoff had already run in the first process, the hosted interaction reached all four specialists and asked for the customer ID. A native outer orchestration waited. A different, unwarmed process rebuilt the graph and continued only Refund from the checkpoint.

That is the continuation I wanted. But a cold standalone process called only Triage and completed before reaching the wait. **The cause is unknown. Running a local handoff first is a diagnostic observation, not a production warmup fix.** I can't turn the positive recovery result into a claim that cold startup is reliable.

Rebuilding also requires more than giving the graph a familiar name. The agent factory sets `ChatClientAgentOptions.Id` to `Id = $"support-{name}-v1"`, giving the four participants stable IDs such as `support-Refund-v1`. Generated participant IDs broke checkpoint compatibility; these versioned IDs allowed Refund-only reconstruction. `SupportHandoff` is a friendly workflow name, not that identity. Outstanding conversations need compatible participant IDs, topology and pinned package/configuration revisions. A new graph version is a migration decision, not a harmless rename.

Even in the successful hosted run, the outer orchestration owns the human-input wait and its two-day timeout. The application must authenticate and correlate the incoming reply; the diagnostic doesn't implement that production endpoint. The inner handoff graph runs in-process and is checkpointed at a durable agent-turn boundary. Its executors aren't each independently scheduled through Durable Task.

Finally, what do I hand back to the application? Raw hosted `AgentResponse.Text` includes intermediate specialist updates, repeated conversation and user messages alongside the request or assessment. It isn't the selected final business answer. The diagnostic's marker checks recognize scripted text only. I still need a structured result contract, selection and validation, reply correlation and business authorization. Neither text containment nor `Completed` authorizes a refund.

For this support service, on these versions, I would keep the direct durable loop until reliable cold startup and the hosted result contract were established. The handoff abstraction does remove real work, and public durable hosting did recover the right specialist. Both facts matter. Neither lets me skip the boundary the customer will depend on tomorrow.

---

## What if each customer wants a different process?

There is another reason I might reach for a graph: the process isn't mine to hard-code anymore. Suppose I'm building contract-review software, and each customer selects the checks it needs.

Customer A wants Legal and Security to review the extracted contract in parallel, then a report. Customer B wants Legal, Risk and Compliance, then a human decision before the report. That sounds configurable. Does it already require a workflow builder?

Here are the actual profiles in [Domain.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Domain.cs):

```csharp
public static readonly ContractProfile CustomerA = new("CustomerA", ["Legal", "Security"], false);
public static readonly ContractProfile CustomerB = new("CustomerB", ["Legal", "Risk", "Compliance"], true);
```

An array of reviewers and one approval flag. I can express that directly:

```csharp
public static async Task<ContractReport> Contracts(TaskOrchestrationContext context)
{
    var profile = context.GetInput<ContractProfile>() ?? throw new ArgumentException("Missing profile");
    Scenarios.Validate(profile);
    var extracted = await context.CallActivityAsync<string>("Extract", "contract");
    var findings = await Task.WhenAll(profile.Reviewers.Select(r =>
        context.CallActivityAsync<string>("ContractReview", new[] { r, extracted })));
    bool approved = true;
    if (profile.HumanApproval)
    {
        context.SetCustomStatus(new ApprovalInput(profile.Name, findings));
        approved = (await context.WaitForExternalEvent<ApprovalReply>("contract-approval", TimeSpan.FromDays(2))).Approved;
    }
    return new(profile.Name, findings.Order().ToArray(), approved);
}
```

I validate that Legal is present and that the reviewers are unique and known. `Task.WhenAll` runs the durable checks in parallel. If the customer needs approval, I wait for an external event. Configuration didn't make this method unreadable.

The graph changes where those choices live. The reviewer executors stay separate; the profile decides which ones get linked and whether the report has a human step in front of it:

```csharp
public static Workflow Contracts(ContractProfile profile)
{
    Scenarios.Validate(profile);
    string prefix = profile.Name;
    var extract = new Step<string, TextValue>($"{prefix}Extract", x => new($"Extracted:{x}"));
    var reviewers = profile.Reviewers.Select(r =>
        new ContractReviewStep($"{prefix}{r}", r)).ToArray();
    var aggregate = new BatchAggregator<Finding, ApprovalInput>($"{prefix}Aggregate", reviewers.Length,
        findings => new(profile.Name, findings.Select(x => $"{x.Source}:{x.Value}").Order().ToArray()));
    var builder = new WorkflowBuilder(extract).WithName($"{prefix}Graph")
        .AddFanOutEdge(extract, reviewers.Select(r => (ExecutorBinding)r))
        .AddFanInBarrierEdge(reviewers.Select(r => (ExecutorBinding)r), aggregate);
    if (profile.HumanApproval)
    {
        var human = RequestPort.Create<ApprovalInput, ApprovalReply>($"{prefix}HumanApproval");
        var save = new ApprovalRequestStep($"{prefix}SaveApproval");
        var report = new ApprovalReportStep($"{prefix}Report");
        return builder.AddEdge(aggregate, save).AddEdge(save, human).AddEdge(human, report).WithOutputFrom(report).Build();
    }
    var directReport = new Step<ApprovalInput, ContractReport>($"{prefix}Report",
        input => new(input.Name, input.Findings, true));
    return builder.AddEdge(aggregate, directReport).WithOutputFrom(directReport).Build();
}
```

Customer B provides a useful contrast with support: an ordinary durable `RequestPort` did wait for human input. The graph saved the findings in workflow state before asking, then recovered them when the reply arrived. The support client's missing chat-turn driver isn't a general absence of human waits.

With immediate replies, both profiles produced the same reports in direct C#, the in-process graph and the durable graph. Waiting until tomorrow introduces a policy difference, though. The native method has a two-day timeout. The ordinary durable request-port dispatcher has no built-in deadline. I must add that policy if I need it; matching timeout behavior and actual expiry weren't established by these runs.

Notice `BatchAggregator`, too. It is application code, not something the fan-in builder silently supplies. Locally, the target receives individual findings. This durable provider batches them. The accumulator accepts scalar and batch inputs and collects the expected number of findings. The graph removes some routing work and leaves this compatibility work in its place.

For the two profiles above, I would still start with the method. Now imagine the next request: Compliance must wait for Risk, Security rejection should send the contract to a remediation subflow, and another customer wants to reuse that subflow before Legal. An array and a flag no longer describe the dependencies.

I could keep extending my interpreter. But if I start implementing generic node readiness, dependency resolution, message dispatch and fan-in state for many shapes, I'm taking on the job a coordination runtime already does. That is a reason to evaluate the graph. The first configuration file wasn't.

The SaaS application still decides which configurations are valid, who may change them, where they are stored and which version a run uses. A builder doesn't decide whether Legal is optional. In these examples, graphs are constructed during worker registration, before execution. That isn't permission to mutate a running graph. A contract already awaiting approval needs its compatible definition when the worker restarts, not today's edited profile.

---

## Does the caller need to know there is a graph?

Go back to the document generator for a moment. Suppose research becomes more involved: make a plan, send it to Web and InternalResearch in parallel, then synthesize the findings. The writer doesn't need to know how all of that happens. It needs a research answer.

I would like to expose that capability as one `AIAgent`, with the internal process hidden behind the same interface other agents use. The research graph in [Graphs.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Graphs.cs) looks like this:

```csharp
public static Workflow Research(bool chatProtocol = false)
{
    // A workflow-as-agent resumes with a new runner on later turns. Factories avoid sharing
    // non-resettable executor instances while the workflow context restores checkpoint state.
    static ExecutorBinding Bind<T>(string id, Func<T> create) where T : Executor =>
        ExecutorBindingExtensions.BindExecutor<T>((_, _) => ValueTask.FromResult(create()), id);

    ExecutorBinding planner = chatProtocol ? Bind("ChatPlanResearch", () => new ChatResearchPlanner()) :
        Bind("PlanResearch", () => new Step<string, TextValue>("PlanResearch", x => new($"Plan:{x}")));
    var web = Bind("WebResearch", () => new Step<TextValue, Finding>("WebResearch", x => new("Web", x.Value)));
    var internalResearch = Bind("InternalResearch", () => new Step<TextValue, Finding>("InternalResearch", x => new("Internal", x.Value)));
    var synthesize = Bind("SynthesizeResearch", () => new BatchAggregator<Finding, TextValue>("SynthesizeResearch", 2,
        x => new(string.Join("|", x.Select(f => $"{f.Source}:{f.Value}").Order()))));
    var output = Bind("ResearchOutput", () => new Step<TextValue, string>("ResearchOutput", x => x.Value));
    return new WorkflowBuilder(planner).WithName(chatProtocol ? "ChatResearchGraph" : "ResearchGraph")
        .AddFanOutEdge(planner, [web, internalResearch])
        .AddFanInBarrierEdge([web, internalResearch], synthesize)
        .AddEdge(synthesize, output).WithOutputFrom(output).Build();
}
```

The research sources and synthesis here are scripted stand-ins. I'm looking at the composition, not evaluating whether an agent found good sources.

The factories matter for reuse. With Workflows 1.29.0, the old shared-instance graph failed its executor-ownership check on the second agent turn. `BindExecutor` creates fresh executors for each runner while workflow-context state restores from the checkpoint. That API was already available; this isn't a new 1.29 feature. Independent review cases likewise construct fresh graphs rather than reusing shared non-resettable executors.

The `chatProtocol` choice is important. `AsAIAgent` isn't a cast that makes any string-processing graph understand a conversation. Hosting requires `List<ChatMessage>` and `TurnToken`, the turn driver from the support example. `ChatResearchPlanner` accepts that protocol and sends a typed plan to the research steps:

```csharp
public sealed class ChatResearchPlanner() : ChatProtocolExecutor("ChatPlanResearch",
    new ChatProtocolExecutorOptions { StringMessageChatRole = Microsoft.Extensions.AI.ChatRole.User, AutoSendTurnToken = false })
{
    protected override ProtocolBuilder ConfigureProtocol(ProtocolBuilder builder) =>
        base.ConfigureProtocol(builder).SendsMessage<TextValue>();

    protected override ValueTask TakeTurnAsync(List<Microsoft.Extensions.AI.ChatMessage> messages, IWorkflowContext context,
        bool? emitEvents, CancellationToken cancellationToken = default) =>
        context.SendMessageAsync(new TextValue($"Plan:{messages.Last(m => m.Role == Microsoft.Extensions.AI.ChatRole.User).Text}"),
            cancellationToken: cancellationToken);
}
```

With that entry point, [EmbeddingProbe.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/EmbeddingProbe.cs) can wrap the process and use it inside another workflow:

```csharp
var inner = Graphs.Research(chatProtocol: true).AsAIAgent(name: "HostedResearch",
    includeWorkflowOutputsInResponse: true);
var outer = new WorkflowBuilder(inner).WithName("HostedResearchOuter").WithOutputFrom(inner).Build();
```

The general hosting path handled multiple turns, session serialization and embedding. That is a useful interface boundary: the consumer asks the research agent, and the internals can evolve as long as the conversation and output contracts remain compatible.

But why couldn't I expose the direct orchestration the same way? I can. [DurableResearchChatClient](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/DurableResearchAdapter.cs) is an application `IChatClient` adapter that schedules `NativeResearch` and waits for the answer. A `ChatClientAgent` wraps it as an `AIAgent`. Here is its non-streaming method:

```csharp
public async Task<ChatResponse> GetResponseAsync(IEnumerable<ChatMessage> messages, ChatOptions? options = null,
    CancellationToken cancellationToken = default)
{
    string query = messages.Last(m => m.Role == ChatRole.User).Text;
    string id = await client.ScheduleNewOrchestrationInstanceAsync("NativeResearch", query, cancellation: cancellationToken);
    InstanceIds.Add(id);
    var result = await client.WaitForInstanceCompletionAsync(id, true, cancellationToken);
    if (result.RuntimeStatus != OrchestrationRuntimeStatus.Completed)
        throw new InvalidOperationException(result.FailureDetails?.ErrorMessage ?? $"Research ended as {result.RuntimeStatus}");
    return new ChatResponse(new ChatMessage(ChatRole.Assistant, result.ReadOutputAs<string>()));
}
```

That path worked too. With a compatible graph, MAF supplies the standard hosting adapter. With direct C#, I write and maintain the adapter. Neither approach has exclusive rights to encapsulation.

They also don't have identical lifetimes. This native adapter starts a new orchestration per chat request, not one durable research conversation per chat session. And when a durable outer workflow invoked the hosted research agent, the inner graph still ran in the general in-process environment. As with support, the durable agent-turn boundary doesn't make each inner executor independently durable. The [hosting implementation](https://github.com/microsoft/agent-framework/blob/924a6e50ec0336f3c965ee8b1151c54085888b6e/dotnet/src/Microsoft.Agents.AI.Workflows/WorkflowHostAgent.cs) shows that boundary in the original source snapshot.

I like the reusable interface. I still have to decide how its retries, cancellation, context size and model cost behave. Hiding three steps behind one agent doesn't turn them into one cheap operation.

---

## Can I build it locally and choose durability later?

If I already have these graphs, translating every edge into a durable method is work I might reasonably want to avoid. The review, contract and ordinary research topologies ran both in-process and through the Durable Task Scheduler emulator. I can test an executor's contract locally, test its routes in an assembled graph, and exercise persistence with the provider. Missing or duplicate messages, termination and state across waits still need tests. Support showed why a green local test isn't enough.

That reuse is real, but the contract accumulator showed why “same topology” doesn't mean “same runtime.” The contract and research graphs needed scalar/batch handling. Record-valued messages avoided observed raw-string wrapping differences. A returning terminal executor supplied the durable final result; a local `YieldOutputAsync` event isn't an interchangeable result-selection mechanism.

Even watching the answer arrive differs. The general run exposes `WorkflowOutputEvent.Data`. The durable client exposes run IDs, statuses, results and polling-based workflow events. I need to use the interface the application actually runs through, not assume its local observer can move unchanged.

Direct Durable Task also runs against the [local scheduler emulator](https://learn.microsoft.com/en-us/azure/durable-task/scheduler/develop-with-durable-task-scheduler). Local testing isn't an exclusive graph benefit. Reusing an existing graph definition is.

### Who decides when the next work starts?

Suppose WebResearch finishes quickly and InternalResearch takes much longer. In a direct orchestration I can use `Task.WhenAny` and react to the early result, if that is the business policy. Giving a graph runtime responsibility for readiness also means accepting its scheduling rules.

The durable [runner](https://github.com/microsoft/agent-framework-durable-extension/blob/7902c6fe910d1e6041746dba8ddd97bb9d332fdc/dotnet/src/Microsoft.Agents.AI.DurableTask/Workflows/DurableWorkflowRunner.cs) in the original extension 1.16.0 source snapshot queues messages and advances in bounded supersteps: dispatch ready executors in parallel, wait for the batch, merge state, then route outputs. That historical implementation reference explains the scheduling model I investigated; it isn't a source pin for extension 1.16.1. That batch boundary may not be the place I would have chosen to wait.

The [dispatcher](https://github.com/microsoft/agent-framework-durable-extension/blob/7902c6fe910d1e6041746dba8ddd97bb9d332fdc/dotnet/src/Microsoft.Agents.AI.DurableTask/Workflows/DurableExecutorDispatcher.cs) in that same historical snapshot runs ordinary executors as durable activities, recognized agent bindings through Durable Agents/entities, request ports through external-event waits and graph subworkflows as sub-orchestrations. These boundaries explain why the custom review executor and direct Durable Agent didn't have the same session behavior.

I gain a shared routing model and independently reusable stages. I give up some direct control over delivery and scheduling. Named nodes can make the flow easier to inspect, or scatter a simple policy across handlers, edge predicates and state updates. For a change request, I want to know where the rule lives and how many places I need to understand before changing it.

None of this establishes a faster or cheaper system. The runs observed overlapping simulated I/O, not comparative throughput, latency or cloud cost. If the superstep boundary matters to my workload, I need to measure that workload. I also still own payload and history limits, agent context, replay compatibility and workflow versions.

---

## Why choose one style for the whole application?

There is no requirement to convert the order process just because the fraud team wants a graph.

I want the order's business sequence to stay obvious: validate, reserve inventory, obtain a fraud decision, then charge and fulfill. A rejected order releases inventory. The fraud capability can coordinate its own screening, agent analysis and decision inside a separately durable graph.

The outer method in [Native.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Native.cs) keeps those order rules together:

```csharp
public static async Task<string> Order(TaskOrchestrationContext context)
{
    string order = context.GetInput<string>() ?? throw new ArgumentException("Missing order ID");
    await context.CallActivityAsync<string>("ValidateOrder", order);
    await context.CallActivityAsync<string>("ReserveInventory", order);
    // Application activity adapter, not a Microsoft native subworkflow invocation API.
    var fraudTask = context.CallActivityAsync<string>("FraudBridge", order);
    using var deadlineCancellation = new CancellationTokenSource();
    var deadline = context.CreateTimer(TimeSpan.FromMinutes(5), deadlineCancellation.Token);
    if (await Task.WhenAny(fraudTask, deadline) != fraudTask)
    {
        await context.CallActivityAsync<string>("ReleaseInventory", order);
        return "DeadlineExceeded"; // Cancelling the timer/parent does not cancel a separately started child.
    }
    deadlineCancellation.Cancel();
    string fraud = await fraudTask;
    if (fraud != "allow")
    {
        await context.CallActivityAsync<string>("ReleaseInventory", order);
        return "Rejected";
    }
    var retry = TaskOptions.FromRetryPolicy(new RetryPolicy(3, TimeSpan.FromSeconds(1)));
    await context.CallActivityAsync<string>("Charge", order, retry);
    return await context.CallActivityAsync<string>("Fulfill", order);
}
```

The connection isn't a native nested-workflow shortcut. `FraudBridge` is an application activity that calls this client bridge in [RuntimeHost.cs](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/RuntimeHost.cs):

```csharp
private static async Task<string> RunFraud(IServiceProvider services, string order)
{
    var workflowClient = services.GetRequiredService<IWorkflowClient>();
    var run = await workflowClient.RunAsync("FraudGraph", order);
    return await ((IAwaitableWorkflowRun)run).WaitForCompletionAsync<string>()
        ?? throw new InvalidOperationException("Missing fraud outcome.");
}
```

The activity starts the separate durable graph and waits for it. The client wait doesn't run on the replaying orchestration thread. The order method owns compensation, the charge retry policy and the five-minute deadline; the fraud graph owns its internal executor/message coordination. The screening in this example is small, so I would only choose the graph if the real fraud process needed that composition.

Now follow a late fraud decision. The order's timer can win, release inventory and return `DeadlineExceeded`. That does not cancel the separately admitted fraud run. The application needs child correlation and cancellation propagation; cancelling the parent's timer isn't that protocol.

There is a capacity consequence too. While waiting, each bridge holds an activity slot. Fill the pool with waiting bridges and the child activities may have nowhere to run. Admission, stable child identities, persisted correlation, retry deduplication and capacity isolation belong to this integration, not to `WorkflowBuilder`.

The approved path fulfilled the simulated order. The rejected path released inventory without charging. Repeating the approved order left one entry in the charge ledger, but that ledger and child deduplication are process-local dictionaries. They teach the sequence, not crash-safe admission or exactly-once payments. External-effect idempotency must be enforced by the application and the receiving system.

The deadline and retry policy compiled. Actual deadline expiry and a transient charge failure weren't exercised, and no live payment service was involved. The useful result here is the composition boundary: I can leave business orchestration in C# and use a graph where agent coordination needs it, without pretending the bridge is free.

---

## If you want to run the examples

The standalone [comparison project](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/README.md) keeps the full registrations, adapters and commands beside these excerpts. The December 22 full run passed 136 assertion observations using real runtimes, scripted agents and a same-machine Durable Task Scheduler emulator. A separate focused review-only run passed 95 assertions covering the simplified agent I/O and invalid review replies. These are assertion counts, not counts of distinct scenarios. Native support recovery stopped a worker at a quiescent human-input wait and resumed in another process while the scheduler stayed alive. The separate hosted diagnostic recovered only Refund in a different, unwarmed process, but only after the first process had executed a local handoff before durable hosting. Replies arrived in seconds, not two days. These runs don't establish live-model quality, cloud failover, a mid-model-call crash, production authorization or a performance ranking. The hosted cold-start behavior and structured business-result selection remain unresolved in this tested package set.

The tested package set is [MAF Workflows 1.29.0](https://www.nuget.org/packages/Microsoft.Agents.AI.Workflows/1.29.0), [Durable extension 1.16.1](https://www.nuget.org/packages/Microsoft.Agents.AI.DurableTask/1.16.1), Durable Task [client](https://www.nuget.org/packages/Microsoft.DurableTask.Client.AzureManaged/1.28.0) and [worker](https://www.nuget.org/packages/Microsoft.DurableTask.Worker.AzureManaged/1.28.0) 1.28.0, and [Microsoft.Extensions.Hosting 11.0.1](https://www.nuget.org/packages/Microsoft.Extensions.Hosting/11.0.1), with .NET SDK 10.0.405 targeting `net10.0`. The [project manifest](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/Comparison.csproj) and lock file identify the dependencies. The README pins the exact emulator image used for this run.

Clone the standalone repository, then start the local emulator as described in its [README](https://github.com/tamirdresher/maf-workflow-vs-durable-task/blob/688e71562d3afd82781c9315d7a4178fddf778a7/README.md). From that repository's root, the build and comparison commands are:

```powershell
git clone https://github.com/tamirdresher/maf-workflow-vs-durable-task.git
cd maf-workflow-vs-durable-task
dotnet restore --configfile .\NuGet.Config --locked-mode -p:TreatWarningsAsErrors=true
dotnet build --no-restore --warnaserror
dotnet run --no-build
```

Use the supplied project-local `NuGet.Config`; the README also includes the separate-process recovery commands and opt-in hosted diagnostic, clearly separated from normal registration. These examples are intentionally not production support, contract or payment systems.

The locked restore and build finished with zero warnings and errors, and the warning-level analyzer check passed. The December 22 package checks reported no outdated direct dependencies and no known vulnerable packages, including transitives. That is a time-bound audit result, not a guarantee, and it doesn't mean every transitive dependency is the newest release.

---

## What am I actually buying with the graph?

For the document generator, not much yet. The method already tells me how the draft moves and when the process stops. For the two contract profiles, an array, a flag and `Task.WhenAll` still express the requirements clearly.

Support changed the question. Once Technical could transfer the conversation to Billing and Refund needed to remain the active specialist across turns, there was real protocol machinery to delegate: tools, allowed routes, speaker state and shared conversation. MAF provides that machinery. It doesn't provide my global budget, authentication, authorization, domain schemas, context policy or safe version migration.

And the customer returning tomorrow made the provider boundary unavoidable. A graph that worked locally didn't establish the direct durable client's chat protocol. Public hosting did preserve the handoff checkpoint across processes, with the unresolved cold-start qualification. I would not choose the abstraction until the exact path my application needs is reliable.

That's how I would make the decision: name the coordination responsibility I want to stop owning, then check what replaces it and what stays mine. Sometimes the answer is reusable executors and message routing. Sometimes it's a standard agent interface. Sometimes it's a small method I can already read.

I don't need to get rid of `await`. I need to decide who remembers the work, who moves the conversation forward, and who is allowed to make the business decision. Those can be different components. The arrows are useful when they help me keep those boundaries clear.
