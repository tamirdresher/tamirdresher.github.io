---
layout: post
title: "OneDrive Kept Asking for My Passkey. My Credential Manager Was Full."
date: 2026-12-22
description: "My OneDrive passkey loop started with a failed credential write. How I traced it to a full Windows Credential Manager and cleaned up old Copilot CLI MCP logins."
image: /assets/onedrive-passkey-loop-credential-manager/credential-write-loop.png
tags: [onedrive, windows, debugging, github-copilot, mcp]
---

*My passkey worked, but OneDrive kept asking for it. The failure that mattered was an earlier write to Windows Credential Manager.*

I just wanted to add my personal OneDrive account.

My work account was already syncing. I opened the OneDrive app on my Windows 365 Cloud PC, added my personal Microsoft account, and got the familiar "Face, fingerprint, PIN or security key" prompt. I used my passkey, it succeeded, and Windows brought me right back to the same prompt.

I tried again. Same result. Apparently proving that I was me once was not enough :-)

The eventual cause had nothing to do with my passkey. Windows Credential Manager was full, mostly with OAuth credentials from GitHub Copilot CLI's MCP server connections. Windows could authenticate me, but it could not save the credential needed to finish adding the account.

Naturally, it expressed this storage problem by asking me to authenticate again. I did not find that particularly helpful.

## Why I stopped blaming the passkey

I access the Cloud PC from my physical PC through the Windows App over RDP. That made passkey redirection an obvious suspect.

But the WebAuthn assertion succeeded. Windows' `Microsoft-Windows-Shell-Core/Operational` log recorded `Identity.Fido.Successful`, followed by `MSA.SaveAuthStateForAddAccount` and `saveAuthStateAndCompleteStatus` reporting `"success"`. Then `_loadURLInWebView` loaded the sign-in page again under the same correlation ID.

I also tried "Other ways to sign in" and used my password. That brought me back to the same page. Changing the way I proved my identity did not change the result.

Adding the account through Settings > Accounts > Email & accounts made it appear in the list, but the account's credential diagnostic flag, `IsMissingCred`, remained `1`. OneDrive's log reported `(Code:1200) The credential is invalid`.

The account was listed in Settings. That did not mean Windows had saved a usable credential for it.

## Where I went looking

The easy first look is **Event Viewer > Applications and Services Logs > Microsoft > Windows > Shell-Core > Operational**. That is where I saw the passkey succeed and the page reload, but nothing explaining why. With OneDrive reporting an invalid credential and `IsMissingCred` still at `1`, my question became: why did Windows have no saved credential?

Personal Microsoft account sign-in on Windows goes through the Microsoft Account Sign-in Assistant service, `wlidsvc`. Its detailed diagnostics come from the `Microsoft-Windows-LiveId` provider through Event Tracing for Windows (ETW). There was no LiveId channel to open in Event Viewer, so I had to record that provider myself.

My first capture gave me another convincing suspect: `WLIDAcquireTokensWithNGC` failed with `0x8004882E`, alongside `GetMissingCredentialErrorCode`. NGC refers to the Windows Hello key container.

That fitted what I was seeing elsewhere. `dsregcmd /status` said Windows Hello would not be provisioned in this remote session, and Settings offered only Password under sign-in options. I spent time following that explanation, but the missing credential was a consequence of an earlier failure.

Repeated failures also pushed OneDrive into an older embedded-browser sign-in path. That produced `unsupported_response_type`, saying `'token' is disabled for this app`, and OneDrive error `0x8004de80`. Restoring the normal Windows account flow removed that detour. It did not fix the loop.

## The first failed write

My first trace only showed the NGC symptom. I captured a second trace, this time starting before I clicked Sign in and stopping after the page came back. That distinction mattered: I needed to see the attempt that failed to save the credential, not just Windows trying to use an already-missing one.

To capture that attempt, run this from PowerShell as administrator on the affected machine (members of Performance Log Users can also do it):

```powershell
logman start liveid -p Microsoft-Windows-LiveId 0xffffffffffffffff 0xff -o "$env:TEMP\liveid.etl" -ets
```

Start the sign-in from scratch, complete the passkey or password step, and wait for the page to come back. Then stop recording and read the matching events in time order:

```powershell
logman stop liveid -ets
Get-WinEvent -Path "$env:TEMP\liveid.etl" -Oldest |
    Where-Object Message -match 'CredWriteW|Not enough memory|80070008|8004882E' |
    Format-Table TimeCreated, Message -Wrap
```

This is not a log file Windows has already saved for you. Recording creates the ETL file at the path passed to `logman` with `-o`, here `$env:TEMP\liveid.etl`. `Get-WinEvent` needs `-Oldest` when reading an ETL file. The raw trace can contain account identifiers and device details, so do not post it publicly. If you only want to check whether you have the same credential-store problem, skip tracing and use the count and optional probe examples [below](#checking-without-printing-credentials).

In that second capture, the first failure after I completed the fresh web sign-in was the credential write:

```text
+CredmanUtility::CredWriteW
ChunkAndWriteProofOfPossessionTokenCacheEntry
  Not enough memory resources are available to process this command.
UpdateProofOfPossessionTokenInAuthPackage failed with hr = 0x80070008
CAuthInfo::WriteToCache failed 0x=80070008
WLIDPersistCredential ... 0x80070008
```

I shortened the trace to the relevant messages. `0x80070008` wraps Win32 error 8, [`ERROR_NOT_ENOUGH_MEMORY`](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-).

The machine had plenty of RAM. What it could not do was accept another write to the credential store.

I tested that directly with throwaway generic credentials, removing each afterward. A 64-byte blob saved. A 2,560-byte blob failed with error 8. A binary search found that only about 1,093 bytes still fit.

2,560 bytes is the largest blob Windows allows for a single credential. The [`CredentialBlobSize` documentation](https://learn.microsoft.com/en-us/windows/win32/api/wincred/ns-wincred-credentialw) writes it as `CRED_MAX_CREDENTIAL_BLOB_SIZE`, or `5*512` bytes. I could not find a documented total store quota, so I am not treating my observed entry count or byte total as a universal Windows limit.

Now the sequence made sense. Web sign-in succeeded, saving the credential failed, and the next token request could not find what it needed. The missing-credential error was real, but it was not the first failure.

[Open the failure-chain diagram as SVG]({{ '/assets/onedrive-passkey-loop-credential-manager/credential-write-loop.svg' | relative_url }}).

## What had filled Credential Manager?

My snapshot contained 304 entries and about 379 KB of credential blobs.

There were 192 `copilot-keychain-chunk.*` entries and 61 `*.copilot-mcp-oauth` parent entries. Together, they accounted for about 87% of the stored bytes. The parent records and chunks hold Copilot CLI's MCP OAuth logins.

Most dated from October 15 through 23, when I had run many CLI sessions in parallel, signing in to MCP servers.

I found public reports that sounded very familiar. [github/copilot-cli#5473](https://github.com/github/copilot-cli/issues/5473) includes [an Office account sign-in failure with the same `WLIDPersistCredential` error](https://github.com/github/copilot-cli/issues/5473#issuecomment-6973128909). A [collaborator explained](https://github.com/github/copilot-cli/issues/5473#issuecomment-6984684780) that successful rewrites cleaned up previous chunks in then-current builds, but orphaned chunks from earlier builds or failed cleanups were not swept.

[github/copilot-cli#5591](https://github.com/github/copilot-cli/issues/5591) reports credential-write failures in unrelated applications, followed by recovery after removing Copilot entries.

Those reports matched my trace and my failed write test. They do not make a full credential store the explanation for every OneDrive sign-in loop, but they gave me a concrete reason to check the stored MCP logins.

## Checking without printing credentials

I would start in a normal PowerShell session as the affected Windows user, on the affected machine. This read-only check prints counts, not credential names. It assumes English `cmdkey` output:

```powershell
$targets = @(cmdkey /list | Select-String '^\s*Target:')
[pscustomobject]@{
    Total = $targets.Count
    CopilotChunks = @($targets | Where-Object {
        $_ -match 'copilot-keychain-chunk\.'
    }).Count
    CopilotMcpParents = @($targets | Where-Object {
        $_ -match '\.copilot-mcp-oauth\s*$'
    }).Count
}
```

Counts are a clue, not a capacity measurement. The optional probe below makes one 2,560-byte write using dummy data and immediately deletes it. **Unlike counting, this changes the store briefly.** Error 8 reproduces the exhausted-store symptom; it does not identify which application filled it. Other errors need separate investigation.

<details markdown="1">
<summary>Windows API helper for the optional probe and cleanup examples</summary>

Load this helper before using either example. It uses the documented [CredEnumerateW](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credenumeratew), [CredWriteW](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-credwritew), and [CredDeleteW](https://learn.microsoft.com/en-us/windows/win32/api/wincred/nf-wincred-creddeletew) APIs. Enumeration copies metadata, not secret blob contents, into managed objects.

```powershell
if (-not ('WinCredBlog' -as [type])) {
Add-Type @'
using System;
using System.ComponentModel;
using System.Runtime.InteropServices;
public static class WinCredBlog {
    [StructLayout(LayoutKind.Sequential, CharSet=CharSet.Unicode)]
    public struct Credential {
        public uint Flags, Type;
        [MarshalAs(UnmanagedType.LPWStr)] public string Target, Comment;
        public long LastWritten;
        public uint BlobSize;
        public IntPtr Blob;
        public uint Persist, AttributeCount;
        public IntPtr Attributes;
        [MarshalAs(UnmanagedType.LPWStr)] public string Alias, UserName;
    }
    [DllImport("advapi32.dll", CharSet=CharSet.Unicode, SetLastError=true)]
    static extern bool CredEnumerateW(string filter, uint flags,
        out uint count, out IntPtr entries);
    [DllImport("advapi32.dll")]
    static extern void CredFree(IntPtr buffer);
    [DllImport("advapi32.dll", CharSet=CharSet.Unicode, SetLastError=true)]
    static extern bool CredWriteW(ref Credential credential, uint flags);
    [DllImport("advapi32.dll", CharSet=CharSet.Unicode, SetLastError=true)]
    static extern bool CredDeleteW(string target, uint type, uint flags);
    public static Credential[] List() {
        uint count; IntPtr entries;
        if (!CredEnumerateW(null, 0, out count, out entries)) {
            int error = Marshal.GetLastWin32Error();
            if (error == 1168) return new Credential[0];
            throw new Win32Exception(error);
        }
        try {
            var result = new Credential[count];
            for (int i = 0; i < count; i++) {
                var pointer = Marshal.ReadIntPtr(entries, i * IntPtr.Size);
                result[i] = (Credential)Marshal.PtrToStructure(
                    pointer, typeof(Credential));
                result[i].Blob = IntPtr.Zero;
            }
            return result;
        } finally { CredFree(entries); }
    }
    public static void Delete(string target) {
        if (!CredDeleteW(target, 1, 0)) {
            int error = Marshal.GetLastWin32Error();
            if (error != 1168) throw new Win32Exception(error);
        }
    }
    public static int Probe() {
        IntPtr blob = Marshal.AllocHGlobal(2560);
        bool written = false;
        var credential = new Credential {
            Type=1, Target="onedrive-capacity-probe." + Guid.NewGuid().ToString("N"),
            UserName="capacity-probe", BlobSize=2560, Blob=blob, Persist=2
        };
        try {
            Marshal.Copy(new byte[2560], 0, blob, 2560);
            written = CredWriteW(ref credential, 0);
            return written ? 0 : Marshal.GetLastWin32Error();
        } finally {
            try { if (written) Delete(credential.Target); }
            finally { Marshal.FreeHGlobal(blob); }
        }
    }
}
'@
}
```

</details>

After loading the helper, the optional one-shot probe is:

```powershell
$code = [WinCredBlog]::Probe()
"CredWrite result: $code (0 = success; 8 = resource exhaustion)"
$remaining = @(cmdkey /list |
    Select-String 'onedrive-capacity-probe\.').Count
"Remaining probe entries: $remaining"
if ($remaining -ne 0) { throw 'Probe cleanup needs attention.' }
```

## The cleanup that fixed it

I removed 245 unused MCP OAuth parent and chunk entries dated October 15 through 23. I kept the two newest MCP logins, from November 11 and 22, and every unrelated credential.

Immediately afterward, the store had 59 entries. Twenty consecutive 2,560-byte test writes succeeded and were removed. My next passkey sign-in completed on the first try, `IsMissingCred` changed to `0`, and OneDrive started "Downloading changes".

After all that investigation, I did not need a different passkey. I needed room to save the result.

For a similar cleanup, I would close Copilot CLI sessions first and review age-based candidates. **Old does not mean expired or orphaned. Deleting a saved MCP login means signing in to that server again.** This is a workaround, not a permanent fix.

The function below uses the shared `UserName` metadata value to group a parent with its chunks. It skips groups without exactly one parent and retains any group with a recent member. It prints only numbered groups and aggregate metadata. The default is dry-run; deletion requires `-Apply`, with confirmation:

```powershell
function Remove-OldCopilotMcpLogin {
    [CmdletBinding(SupportsShouldProcess, ConfirmImpact='High')]
    param(
        [ValidateRange(1,36500)][int]$OlderThanDays = 45,
        [switch]$Apply
    )
    $cutoff = [datetime]::UtcNow.AddDays(-$OlderThanDays)
    $groups = [WinCredBlog]::List() | Where-Object {
        $_.Type -eq 1 -and $_.UserName -and (
            $_.Target -like '*.copilot-mcp-oauth' -or
            $_.Target -like 'copilot-keychain-chunk.*')
    } | Group-Object UserName -CaseSensitive
    $number = 0
    foreach ($group in $groups) {
        $parents = @($group.Group | Where-Object {
            $_.Target -like '*.copilot-mcp-oauth'
        })
        if ($parents.Count -ne 1) { continue }
        $newest = $group.Group | ForEach-Object {
            [datetime]::FromFileTimeUtc($_.LastWritten)
        } | Sort-Object -Descending | Select-Object -First 1
        if ($newest -ge $cutoff) { continue }
        $number++
        [pscustomobject]@{
            Login = $number; Entries = $group.Count
            NewestWriteUtc = $newest; ApplyRequested = [bool]$Apply
        }
        if ($Apply -and $PSCmdlet.ShouldProcess(
            "saved MCP login $number", 'Delete parent and chunks')) {
            foreach ($credential in $group.Group) {
                [WinCredBlog]::Delete($credential.Target)
            }
        }
    }
}
Remove-OldCopilotMcpLogin -OlderThanDays 45
# Only after reviewing candidates and accepting reauthentication:
# Remove-OldCopilotMcpLogin -OlderThanDays 45 -Apply
```

This deliberately leaves parentless chunks alone. It does not prove a login is unused or coordinate with running writers. I would not turn it into an unattended cleanup job.

## What I would check next time

I used Copilot CLI and my AI agents to help trace and test a problem caused largely by Copilot CLI's stored credentials. Yes, I appreciate the irony.

The useful part was being able to test the explanation. The credential write failed before cleanup and succeeded afterward. Then the real OneDrive sign-in worked too.

Credential Manager is shared infrastructure for the current Windows user. Office and Git credential prompts appear in the public reports as well. If several applications suddenly cannot save their logins, I would check the credential store before assuming that every application has developed an unrelated authentication problem.

In my case, the first failure after I completed sign-in was a credential write. The repeated passkey prompt was just where I could see the damage. Next time, I want to capture the whole attempt and find its first failure before spending time fixing an authenticator that already worked.
