---
name: powershell-module-compat
description: "Use when installing or running PowerShell modules for M365, Entra, Exchange Online, Graph, Power Platform, SharePoint or Azure, especially pwsh 7 on macOS or Linux. Symptoms: \"term '...' is not recognized\" after Import-Module, \"unapproved verbs\", \"manifest definition does not match\" (0x80131040), \"running scripts is disabled\", SharePoint admin \"unauthorized\", \"Argument types do not match\", one-item list returned as a scalar, bash syntax pasted into PowerShell. Not for Windows PowerShell 5.1-only hosts."
metadata:
  version: 1.3.0
---

# PowerShell module compatibility pre-flight

> **Skill marker**: begin your reply with `[skill: powershell-module-compat]` on its own line.

## Overview

M365 / Azure / Power Platform PowerShell modules are frequently built for **Windows
PowerShell 5.1 (Desktop edition)** and carry Windows-only assumptions. On **pwsh 7
(Core) on macOS or Linux** they often `Import-Module` cleanly, then their cmdlets are
silently absent or their auth layer never loads. `Install-Module` succeeding proves
nothing. **Check compatibility before you rely on a cmdlet, do not install-and-try.**

Core principle: module *presence* is not cmdlet *availability*. Verify the exact cmdlet
exists on the exact host before building on it.

## The pre-flight (run BEFORE the real command)

```powershell
$PSVersionTable.PSVersion          # 7.x = Core; 5.1 = Windows PowerShell (Desktop)
$IsWindows                         # $false on the Mac / NUC
Get-Module <module> -ListAvailable | Select-Object Name, Version, CompatiblePSEditions
Import-Module <module>
Get-Command <the-exact-cmdlet-you-need>   # THE test: does it actually exist here?
```

- `CompatiblePSEditions` listing only `Desktop` (no `Core`) => it will not work on pwsh 7. Stop.
- The "unapproved verbs" warning on import is NOT success; it just means something loaded.
  Always follow it with `Get-Command <cmdlet>`. Empty output = the cmdlet is not there.
- Test the SPECIFIC cmdlet, not the module. A module can export command A while its internal
  helper B (in a Windows-only auth assembly) is missing, so A fails at runtime.

## The three escape hatches (when pre-flight fails on pwsh 7 / non-Windows)

1. **Windows PowerShell 5.1** on a Windows box. Fastest when a Windows host is available.
2. **Go straight to the REST API.** Most admin cmdlets are thin wrappers over a documented
   endpoint. Get a token (az-cli `az account get-access-token --resource <aud>`, MSAL, or a
   cert-JWT client assertion) and call the endpoint directly. Fully cross-platform, no module.
3. **Use the cross-platform-supported module variant** where one exists (e.g. the Graph SDK and
   `ExchangeOnlineManagement` support Core; the legacy PowerApps admin modules do not).

## Known M365 traps (verified)

| Module / task | Trap on pwsh 7 / Linux | Cross-platform route |
|---|---|---|
| `Microsoft.PowerApps.Administration.PowerShell` + `.PowerShell` (register mgmt app, `New-PowerAppManagementApp`) | Imports with warning, but `Add-`/`Test-PowerAppsAccount` never load, so the cmdlet can't find its helper | REST: `PUT https://api.bap.microsoft.com/providers/Microsoft.BusinessAppPlatform/adminApplications/{appId}?api-version=2020-06-01` with an `https://service.powerapps.com/` token |
| Exchange Online app-only on Linux | `-CertificateThumbprint` needs the Windows cert store (absent) | `Connect-ExchangeOnline -CertificateFilePath <pfx> -CertificatePassword <secure>` |
| Microsoft Graph app-only | thumbprint-from-store assumptions | Pass the loaded object: `Connect-MgGraph -Certificate $x509` |
| Signing a cert-JWT client assertion by hand (app-only token minting, any M365/Power Platform REST) | `$cert.GetRSAPrivateKey()` throws "does not contain a method named 'GetRSAPrivateKey'": it is an **extension method** (`RSACertificateExtensions`), which pwsh will not dispatch as an instance call. Silent-failure risk: if the signing sits inside a `try/catch`, the token mint fails and the whole surface returns empty with no error | Call the **static** form: `[System.Security.Cryptography.X509Certificates.RSACertificateExtensions]::GetRSAPrivateKey($cert)`, then `.SignData(bytes, [HashAlgorithmName]::SHA256, [RSASignaturePadding]::Pkcs1)`. (`$cert.GetCertHash()` IS a real instance method and works.) |
| `MicrosoftTeams` module, `Connect-MicrosoftTeams` on macOS / Linux (pwsh 7) | Module installs and imports fine (Core build, e.g. 7.9.0), then `Connect-MicrosoftTeams` throws `Unable to load shared library 'kernel32.dll' or one of its dependencies` at connect time: the connect path P/Invokes a Windows-only system library for its token cache / auth broker, so `Install-Module` succeeding proves nothing and the whole `Get-Cs*` federation / external-access / policy surface is unreachable. Seen on 7.9.0; a version regression, not a one-off | For a one-off read, skip PowerShell: the **Teams admin centre GUI** holds the same values (External collaboration -> External access -> **Organization settings** tab = the tenant `Get-CsTenantFederationConfiguration` values like `AllowTeamsConsumer`; the **Policies** tab = the per-user `Get-CsExternalAccessPolicy` set). For scripting: try `Connect-MicrosoftTeams -UseDeviceAuthentication` (device-code flow can avoid the broker); else run from Windows PowerShell 5.1; else pin a known cross-platform module version |
| SharePoint Online site administration on Linux (add / list / remove a site-collection admin, set a site LockState) | The SharePoint Online Management Shell (`Set-SPOUser -IsSiteCollectionAdmin`) is **Windows-only** and will not run on pwsh 7, and PnP.PowerShell's admin cmdlets (`Set-PnPTenantSite -Owners`, `Add-PnPSiteCollectionAdmin`) return `unauthorized` on Linux **even with a correct SharePoint-audience token and every admin role present**: a confirmed PnP bug (pnp/powershell #889 / discussion #3897, systemic since 2024-05-09), not a permission gap on your side. Reinstalling or re-consenting does not help | **CLI for Microsoft 365** (`@pnp/cli-microsoft365`), a **Node.js** tool (not a PowerShell module), which is unaffected and cross-platform: `npm i -g @pnp/cli-microsoft365`, `m365 login --authType deviceCode`, then `m365 spo site admin add --siteUrl <url> --userName <upn> --asAdmin` (and `list` / `remove`). `--asAdmin` uses the admin-centre path, which breaks the need-access-to-grant-access loop. Runs at a bash/zsh prompt, not `PS>` |
| `AIPService` (`Connect-AipService`, Azure Information Protection / rights-management onboarding) on macOS PowerShell | `The term 'Connect-AipService' is not recognized`. Microsoft documents the module for Windows PowerShell 5.1 and PowerShell 7.4 or later (7 support arrived in module 3.1.0.0), and its install guidance only ever mentions Windows; nothing documents macOS or Linux, so there is no Core build for that platform to find. Source: Microsoft Learn, AIPService module overview and the AIPService install prerequisites page, read 2026-12-03 | Run it from a Windows host: `Install-Module -Name AIPService` in the host that will use it (Windows PowerShell 5.1 and PowerShell 7 keep separate per-user module folders, so install it in each one you use). Do not retry `Install-Module` on the Mac; route the task to a Windows host |
| `AIPService` and `ExchangeOnlineManagement` imported in the same session | `The located assembly's manifest definition does not match the assembly reference` (HRESULT 0x80131040) naming `Microsoft.Identity.Client.dll`. The likely cause is two different builds of the authentication library (a .NET process loads only one build of a given assembly), so whichever module loads second fails. Observed; the mechanism is inferred | One module per window. Connect to the first, finish, then do the second in a fresh window. To carry a value across (an ID, a URL, a setting you read), write it to a temp file, read it in the other window, and delete the file straight afterwards. Not the clipboard (see the clipboard trap below), and not a temp file for a secret |
| `Microsoft.Graph.Authentication` after `ExchangeOnlineManagement` in the same pwsh session (seen on macOS) | `Connect-MgGraph` fails: `InteractiveBrowserCredential authentication failed: Method not found: ... WithLogging(...)`. The likely cause is two builds of `Microsoft.Identity.Client` (inferred) | One module per window: start a fresh `pwsh` for Graph. If `Get-MgUser` then says module `Microsoft.Graph.Users` could not be loaded, skip the module and call the API with `Invoke-MgGraphRequest` (in `Microsoft.Graph.Authentication`), for example `-Method PATCH -Uri "v1.0/users/<upn>" -Body @{ accountEnabled = $false }` |
| `Test-IRMConfiguration` on the REST-backed `ExchangeOnlineManagement` module (observed on 3.10.x) | With `-Verbose *>&1` the call came back HTTP 200 and **printed nothing at all**: no `PASS`, no `FAIL`, no result object. An empty result reads as "no problem" and is not one | Treat empty output as **NOT a pass**. Verify against the real configuration instead: read it with `Get-IRMConfiguration`, then prove the behaviour end to end (send a protected test message and open it as the intended recipient). Re-run without the stream redirection to see whether the result object returns |

## Shell syntax: you are in pwsh, not bash

A separate but adjacent trap in the same context: pasting **bash / zsh command syntax into a pwsh prompt**.
pwsh is not bash; they disagree on line-continuation, variable assignment, and how external-command flags
parse. Symptoms: `Missing property name after reference operator` (pwsh read `.17` in an IP/URL as a member
access); `The term '-H' is not recognized`; `could not be loaded ... Import-Module 'TOKEN=$(...'`; a
multi-line `curl` / `scp` / `ssh` that errors on the second line (the `\` was not a continuation).

| bash / zsh | pwsh |
|---|---|
| `VAR=$(cmd ...)` | `$VAR = cmd ...` (or `$VAR = (cmd ...)`) |
| line-continuation `\` at end of line | backtick `` ` `` at end of line, or put it on ONE line |
| `curl -H "A: b" -H "C: d" URL` | keep on one line, or better `Invoke-RestMethod -Uri URL -Headers @{ A='b'; C='d' }` |
| `export X=y` | `$env:X = "y"` |
| heredoc `<<EOF ... EOF` | here-string `@" ... "@`, or just avoid |

Rules of thumb:
- For `scp` / `curl` / `ssh` / `$(...)` / heredocs, run them in a plain **Terminal (zsh)**, not the pwsh
  prompt. Reserve pwsh for actual PowerShell cmdlets (`Invoke-RestMethod`, `Connect-MgGraph`, `Set-Mailbox`).
- If you must stay in pwsh, collapse multi-line unix commands to ONE line (no `\`) and translate REST calls
  to `Invoke-RestMethod` with a `-Headers @{}` hashtable instead of `curl -H`.
- When handing commands to a user, read their prompt first: `PS ...>` is pwsh, `user@host:~$` is bash/zsh.
  Match the command syntax to the prompt they are actually at.

## Single-item collection return silently unwraps to a scalar

A separate, general PowerShell trap, not specific to M365/module compatibility, but caught by the
same pre-flight discipline of testing the exact case rather than trusting the happy path: a function
that builds a `[System.Collections.Generic.List[object]]` (or any array) and returns it with a bare
`return $list` gets **unwrapped to a bare scalar at the caller when the collection holds exactly one
element** (0 or 2+ elements return the real collection type unchanged).

- **Why it's dangerous rather than merely surprising:** the caller's `$result.Count` still reads `1`
  (PowerShell gives every object a synthetic `.Count` member), so nothing looks wrong. The defect
  only shows up if the caller then does something that depends on the object actually being a
  collection: a range-index slice (`$result[0..0]`) on the collapsed scalar silently returns EMPTY
  rather than the one item, with no error and no exception.
- **Fix:** `return ,$list` (the unary comma operator) forces the object through as the collection it
  is, regardless of element count. The caller then has its own half of the contract: see trap 2
  below, since `@(Func ...)` around a comma-returning function nests the array.
- **Who is safe:** a caller that only ever does a plain `foreach ($x in $result)` is unaffected
  either way (it iterates a scalar once, functionally identical to a 1-element array). The risk is
  index access, range slicing, `.Count`-gated branching, or piping into something that behaves
  differently for a scalar vs. an array.
- **Test the 1-item case explicitly.** A happy-path test using 0 or 2+ items will never catch this;
  only an exactly-one-item input exercises the collapse.

## Three more traps in Graph SDK scripts (collections and error handling)

Probed on pwsh 7.6.3 with `Microsoft.Graph.Authentication` 2.40.0. Re-probe on your own versions before
leaning on the exact behaviour; the symptoms are what to recognise.

1. **`@($list)` can throw `Argument types do not match`, depending on how the list was built.** It throws
   when `$list` came from `New-Object System.Collections.Generic.List[object]` and works when it came from
   `[System.Collections.Generic.List[object]]::new()`. Same type name, different construction path. The
   unary-comma return idiom above does not fix it. Use `::new()` everywhere; a static test can grep the
   script for `New-Object ... List`.
2. **`@(SomeFunction ...)` nests the array that a `return ,$array` function hands back.** Assign first,
   then wrap: `$x = SomeFunction ...; $arr = @($x)`. Symptom seen: one garbage element with an empty type
   name, which then read as a genuinely new item.
3. **Never parse an HTTP status out of an exception message.** A throttled `Invoke-MgGraphRequest`
   (it retries a 429 itself, up to three times) ends as an `AggregateException` with a null `Response`,
   and its message embeds the Graph response body. A regex over that message read `retry after 404 seconds`
   as HTTP 404, and a write loop carried on past a failure.
   - Read `$_.Exception.Response.StatusCode` only. If it is unreadable, the status is UNKNOWN: treat that as
     a stop for a write loop, never as success.
   - `$_.ErrorDetails.Message` on this module is the whole HTTP exchange (headers and body), not JSON, so
     `ConvertFrom-Json` on it fails. Extract only the `"code"` token, and never print the dump.

## Five more traps found writing and probing M365 write scripts (2026-10)

Probed on pwsh 7.x on macOS and the Linux NUC with `Microsoft.Graph.Authentication` 2.x. Each was found by a
test or a failed live run in a write surface; the symptoms are what to recognise.

1. **Variable names are case-insensitive, so `$pid` is the read-only automatic `$PID`.** `$pid = ...` throws
   `SessionStateUnauthorizedAccessException`, "Cannot overwrite variable PID because it is read-only or constant",
   and a script that sets `$ErrorActionPreference = 'Stop'` fails closed at the first assignment. A cmdlet
   whose `try/catch` maps every exception to one outcome hides it: the symptom is an unhelpful "status unknown"
   or "could not determine" from a line that has nothing to do with the status. Print
   `$_.Exception.GetType().Name` in the catch before suspecting the data. Use `$pid_` or a descriptive name.
   Assignment throws for these (probed on pwsh 7.6.3 with `Set-Variable`): `$PID`, `$HOME`, `$PSHOME`, `$Host`,
   `$Error`, `$true`, `$false`, `$PSVersionTable`, `$IsWindows`, `$PSCulture`, `$PSUICulture`, `$PSEdition`,
   `$ExecutionContext`, `$ShellId`. These accept the assignment and silently clobber the automatic, which is a
   different hazard: `$args`, `$input`, `$Matches`, `$PSItem`, `$PWD`, `$StackTrace`. A static test over every
   `.ps1` for assignments to either list catches the class; re-probe on your own version, since Windows
   PowerShell 5.1 differs (no `$IsWindows`).
2. **`[Runtime.InteropServices.Marshal]::PtrToStringAuto` on Linux reads a UTF-16 BSTR as ONE character.**
   A password read with `Read-Host -AsSecureString` then `SecureStringToBSTR` and `PtrToStringAuto` came back as
   a single character on the NUC. Use `PtrToStringBSTR` (and `ZeroFreeBSTR` in a `finally`).
3. **`$` in a .NET regex also matches before a final newline; use `\z`.** `'^\d{4}$'` accepts `"1234`n"`.
   A Python `fullmatch` rejects the same string, so a planner and an apply script written in two languages can
   disagree about one value. Anchor with `\z` for any value that is validated and then sent on, and put a
   trailing-newline case in the test.
4. **`pwsh -Command -` with a multi-line script piped on stdin does not run blocks properly.** Symptom: terminal
   escape codes and a `foreach` that silently does nothing. Send the script as `-EncodedCommand` (base64 of the
   UTF-16LE text, one argument) and strip escape codes from the output.
5. **Graph's `authenticationMethodsPolicy/authenticationMethodConfigurations` collection returned HTTP 400.** Read
   each configuration by id (`Fido2`, `MicrosoftAuthenticator`, `Sms`, `Voice`, `TemporaryAccessPass`, `Email`,
   `SoftwareOath`, `X509Certificate`); the registration campaign is on the top-level policy under
   `registrationEnforcement`. And a read script must print only what it read: a constant slipped into the output
   reads as a finding.

## Four session-hygiene traps (2026-12)

Each was met while fixing a Microsoft rights-management setup across a Mac and a locked-down Windows PC.

1. **A gallery module fails to import with "running scripts is disabled on this system".** On a locked-down
   Windows PC the error names one of the module's `.psm1` files and is shown only with
   `Import-Module <name> -Verbose`; a plain import may just say the module failed. Check
   `Get-ExecutionPolicy -List` first to see which scope wins. The safe, temporary fix is per window:
   `Set-ExecutionPolicy -Scope Process -ExecutionPolicy RemoteSigned`, which lapses when the window closes and
   changes nothing machine-wide. If Group Policy sets the policy (`MachinePolicy` or `UserPolicy` in that list),
   the change is overridden or refused: do not fight it. Use PowerShell 7 instead (the route that worked when
   this was met; install the module there too, as it has its own module folder, and check
   `Get-ExecutionPolicy -List` there since a policy can apply to both) or a host that is not locked down.
2. **`@($null).Count` is `1`.** PowerShell wraps `$null` into a one-element array, so "Count is 1" does not
   prove a property or a query result holds a value. This is the same family as the single-item unwrap above:
   a count that reads plausibly while the data is absent. Filter nulls first, then count:
   `@($x | Where-Object { $null -ne $_ }).Count` (0 for a lone `$null`; probed on pwsh 7.6.3). Report
   "has a value" from the filtered count or from the value itself, never from the raw `.Count`.
3. **A "paste the URL from the clipboard" step pastes the wrong thing.** Copying a command out of a chat or web
   page overwrites the clipboard, so a later step that expects the URL (or ID, or value) you copied earlier
   silently pastes the command text instead, and the failure surfaces somewhere unrelated. Hand a value across
   by a temp file (and delete it afterwards) or have the user read it back; never rely on the clipboard
   surviving a step that includes copying anything else. A secret goes through a protected store, not a temp
   file or the clipboard.
4. **macOS has no `timeout` command** (`timeout: command not found`; GNU coreutils installs it as `gtimeout`).
   Do not add a dependency just to bound a long job. Probed on macOS with the stock tools: either
   `perl -e 'alarm 120; exec @ARGV' <command> <args>` (the alarm survives the `exec`; the job dies with exit
   142, SIGALRM) or a `python3 -I` wrapper around `subprocess.run(..., timeout=120)`. For a job that must
   outlive the call, use the harness's background mode instead of a bare `&`.

## Four reading-the-output and pasting traps (2026-12)

Probed on pwsh 7.6.3 on macOS with the stock zsh. The read-only `$pid` trap is already covered above (five more
traps, item 1); it is not repeated here.

1. **A narrow terminal pane mangles `Format-List` and `Format-Table`.** At a narrow width `Format-List` wraps a
   value one character per line, and `Format-Table` shrinks columns, wraps the header (`Descriptio` / `n`) and
   cuts values with an ellipsis (`a fairly …`). Both are display only; the data is intact, but you cannot read
   a value or copy it. Render to a file at a fixed width and read the file instead of the pane:
   `$x | Format-List | Out-String -Width 250 | Set-Content <file>`. For anything a script will parse, skip
   `Format-*` (it emits formatting objects, not data) and use `Select-Object` with `ConvertTo-Json` or
   `Export-Csv`.
2. **A command copied from a chat can carry a look-alike character.** A full-width at sign (U+FF20, `＠`)
   in `$o = ＠()` looks like the array operator, and pwsh reports a parse error pointing at the closing
   bracket ("An expression was expected after '('"), not at the real culprit. Smart quotes and non-breaking
   spaces do the same. Before debugging the syntax, scan the pasted text for non-ASCII:
   `Select-String -Path <file> -Pattern '[^\x00-\x7F]'` (prints the line; map the character with
   `'U+{0:X4}' -f [int]$char`). Retype the character, or paste through a plain-text editor first.
3. **zsh does not word-split an unquoted variable, so `set -- $spec` silently leaves the arguments unsplit.**
   macOS's default shell is zsh, and a loop written for bash (`for spec in a:b c:d; do set -- $spec ...`, or
   `IFS=:; set -- $spec`) gets ONE argument, `a:b`, so later `$1` and `$2` read the wrong thing or empty, with
   no error. Probed: bash with `IFS=:` gives 2 arguments, zsh gives 1, and zsh gives 2 only with
   `setopt sh_word_split`. Split by parameter expansion instead, which behaves the same in both shells:
   `name=${spec%%:*}` and `value=${spec##*:}`. Print `$#` or the pieces once before trusting a loop.
4. **An empty `Format-List` is not proof that the command ran.** `$null | Format-List`, and a filter that matched
   nothing, print nothing and raise no error, exactly as a successful query with a clean result would. A
   misspelt cmdlet name inside `-ErrorAction SilentlyContinue` or a `try/catch` looks the same. Before reading
   silence as "nothing to report", check the command exists (`Get-Command <cmdlet>`) and read the real
   configuration or object another way (a count, `Get-Member`, the setting itself). Same family as an empty
   `Test-IRMConfiguration` above: absence of output is not a result.

## Testing a real .ps1 against a fake: shadow the cmdlet

A function shadows a cmdlet of the same name, so a test can run the REAL script against an in-memory fake
(`function Invoke-MgGraphRequest`, `Connect-MgGraph`, `Read-Host`, `Import-Module`) with no network and no
sign-in.

- **The fake must fail the way the real module fails, or it proves nothing about the error path.** A
  first-version fake that threw plain exceptions hid trap 3 entirely. Model the real shapes: an exception
  carrying `Response.StatusCode`, an `ErrorRecord` with `ErrorDetails`, and an exception with no
  `Response` at all.
- `[Environment]::Exit` inside the fake models a hard kill, which is the only honest test of a script
  that claims to write its results incrementally.

## Red flags

- Pasting a bash `$(...)`, `\` line-continuation, `export`, heredoc, or `curl -H` command into a `PS>` prompt
  (run it in zsh/bash, or translate to pwsh).
- Handing a user a multi-line unix command without checking whether their prompt is `PS>` or `$`.
- About to `Install-Module` a Power Platform / M365 admin module on the Mac or NUC without
  checking `CompatiblePSEditions` first.
- Treating an "unapproved verbs" import warning as success.
- Retrying `Install-Module` / `Import-Module` after a "term is not recognized" error, instead
  of concluding the edition/platform is wrong.
- An `Unable to load shared library 'kernel32.dll'` (or any Windows DLL) error from an M365 module
  cmdlet on macOS/Linux: that code path P/Invokes a Windows-only library. Do not retry or reinstall;
  switch to the GUI / REST / Windows route. (Seen on `Connect-MicrosoftTeams` 7.9.0.)
- Assuming a cmdlet exists because the module "installed fine".
- Reaching for `-CertificateThumbprint` on a Linux/macOS host.
- A function returning a built-up List/array with a bare `return $list`, where the caller does
  anything more than a plain `foreach` over the result: check the 1-item case explicitly, since
  0- and 2+-item returns hide the collapse.
- `@($list)` throwing `Argument types do not match`, or `@(Func ...)` giving one odd element with an
  empty type name: check how the list was built (`New-Object` versus `::new()`) and whether `Func`
  returns `,$array`, before suspecting the data.
- A write loop that decides what to do from a status regex-matched out of an exception message, or from
  `ConvertFrom-Json` on `ErrorDetails.Message`. Read `Response.StatusCode`; unreadable means UNKNOWN and
  stops the loop.
- A test fake for `Invoke-MgGraphRequest` (or any Graph cmdlet) that throws plain exceptions: it cannot
  reach the error path the real module takes.
- `Connect-AipService` "not recognized" on a Mac: the module is a Windows module. Move to a Windows host; do
  not retry the install.
- Loading `AIPService` and `ExchangeOnlineManagement` into one window, or stopping at a
  `Microsoft.Identity.Client.dll` "manifest definition does not match" error instead of using a second window.
- Reading `.Count` of 1 as "the property has a value" without filtering `$null` first.
- Assigning to `$pid`, `$HOME`, `$Host`, `$Error` or another read-only automatic, then reading a vague
  "status unknown" from a `try/catch` that swallowed the exception type.
- A compliance or configuration test cmdlet (`Test-IRMConfiguration`) that returns nothing, read as a pass.
- A step that says "paste from the clipboard" after the user has copied anything else in between.
- `timeout ...` in a command meant for macOS.
- Reading a value off a narrow pane (`Format-List` one character per line, a table cut with an ellipsis)
  instead of writing it to a file with `Out-String -Width 250`.
- A parse error on a line that looks right, from a command pasted out of a chat: scan it for non-ASCII
  look-alikes (U+FF20, smart quotes) before touching the syntax.
- `set -- $var` or `IFS=: read` logic written for bash and run under zsh without checking `$#`.
- Silence from `Format-List` or a filtered query read as "nothing found" without `Get-Command` and a second
  read of the real setting.

## Bottom line

Before running a PowerShell M365/Azure/Power Platform op on pwsh 7 or non-Windows: check
PSVersion, `$IsWindows`, `CompatiblePSEditions`, and `Get-Command <the-cmdlet>`. If it's
Desktop-only, don't fight the module, drop to Windows PS 5.1 or the REST API. Module installed
is not cmdlet available.

## Scope notes (moved from the description)

Use before installing, importing, or running any PowerShell module for an M365 / Entra / Exchange Online / Microsoft Graph / Power Platform / Azure operation, especially on pwsh 7 (PowerShell Core) on macOS or Linux (the NUC). Fires on symptoms - "The term '<cmdlet>' is not recognized" after a successful Import-Module; a module that imports with an "unapproved verbs" warning but whose cmdlets are then missing; Add-PowerAppsAccount / Test-PowerAppsAccount / New-PowerAppManagementApp not found; an M365 module that "installs fine but does nothing"; Desktop-vs-Core or Windows-PowerShell-5.1-vs-pwsh-7 edition mismatch. NOT for guaranteed Windows PowerShell 5.1 environments, NOT for non-PowerShell tooling. Covers the pre-flight check (PSVersion + $IsWindows + CompatiblePSEditions + Get-Command the SPECIFIC cmdlet after import) and the three escape hatches (Windows PowerShell 5.1, the REST API with an az-cli / MSAL / cert-JWT token, or a cross-platform module), plus the known M365 traps (Power Platform admin modules, EXO cert-file-vs-thumbprint, Graph X509Certificate2). ALSO covers the adjacent bash-vs-pwsh shell-syntax trap - pasting unix command syntax into a PowerShell prompt - symptoms "Missing property name after reference operator", "The term '-H' is not recognized", "could not be loaded ... Import-Module 'TOKEN=...'", a multi-line curl / scp / ssh failing on the second line, a bash $(...) / VAR= assignment / backslash line-continuation / export / heredoc rejected at a PS> prompt; fix by running unix commands in zsh/bash or translating REST calls to Invoke-RestMethod -Headers @{}. ALSO covers the SharePoint-admin-from-Linux escape - the Windows-only SharePoint Online Management Shell (Set-SPOUser -IsSiteCollectionAdmin) does not run on pwsh 7, and PnP.PowerShell admin cmdlets (Set-PnPTenantSite -Owners, Add-PnPSiteCollectionAdmin) return 'unauthorized' on Linux even with a correct SharePoint-audience token and full admin roles (pnp/powershell #889, systemic since 2024-05-09), so both route to CLI for Microsoft 365 (@pnp/cli-microsoft365, a Node.js tool, m365 spo site admin add/remove --asAdmin). ALSO covers the single-item-collection-return trap - a function that builds a List/array and returns it with a bare `return $list` unwraps to a bare scalar at the caller when the collection holds exactly one element (0 or 2+ elements return the real collection type), so `$result.Count` still reads 1 but a later range-index slice (`$result[0..0]`) on the collapsed scalar silently returns empty with no error; fix with the unary comma operator, `return ,$list`. ALSO covers three more pwsh 7 traps seen with Microsoft.Graph.Authentication: 'Argument types do not match' from @($list) on a List made with New-Object; a phantom nested element after @(Func ...) where Func does `return ,$array`; a write loop that carried on past a failure because an HTTP status was regex-parsed out of an exception message (a throttled Invoke-MgGraphRequest, 'retry after 404 seconds' read as a 404). Also covers testing a real .ps1 by shadowing a cmdlet with a same-named function, where the fake must fail the way the real module fails. ALSO covers a Windows-module and session-hygiene set - symptoms "Connect-AipService is not recognized" on macOS (the AIPService module is a Windows module), "running scripts is disabled on this system" on a module's .psm1 during Import-Module, "The located assembly's manifest definition does not match the assembly reference" (0x80131040, Microsoft.Identity.Client.dll) when AIPService and ExchangeOnlineManagement share a session, a try/catch that reports "status unknown" because the script assigned to a read-only variable such as $pid (SessionStateUnauthorizedAccessException), `@($null).Count` reading 1, Test-IRMConfiguration returning no output at all, a pasted "URL from the clipboard" that is really the last command copied, and "timeout: command not found" on macOS. ALSO covers reading and pasting traps - Format-List printing one character per line or Format-Table cutting values with an ellipsis in a narrow pane (write to a file with Out-String -Width 250), a command pasted from a chat that carries a look-alike character such as the full-width at sign U+FF20, `set -- $var` leaving zsh arguments unsplit, and an empty Format-List read as proof the command ran.
