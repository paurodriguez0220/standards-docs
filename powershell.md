## Purpose

How I write PowerShell for automation and tooling scripts. Distilled from the
`home-infra` scripts, where two of these rules were learned by being bitten.

Applies to any `.ps1` in a repo — bootstrap scripts, task runners, CI helpers.

---

## Target Windows PowerShell 5.1

Assume 5.1 unless a project explicitly requires PowerShell 7. It is what ships with
Windows, so it is what a script will be run under on a machine you have not configured.

These are **not available** in 5.1 and are a parser error, not a runtime failure — the
script will not load at all:

| Not available | Use instead |
| --- | --- |
| Ternary `$x ? $a : $b` | `if ($x) { $a } else { $b }` |
| Null-coalescing `??` | `if ($null -eq $x) { ... }` |
| Null-conditional `?.` | Explicit `$null` check |
| Pipeline chain `&&` / `\|\|` | `A; if ($?) { B }` |
| `ConvertFrom-Json -AsHashtable` | Work with the `PSCustomObject` |

Declare the floor at the top of every script so the failure is a clear message rather
than a syntax error:

```powershell
#Requires -Version 5.1
```

---

## Native Command stderr Will Kill Your Script

The trap most likely to cost an hour. In 5.1, redirecting a native executable's stderr
wraps each line in an `ErrorRecord` (`NativeCommandError`). Under
`$ErrorActionPreference = 'Stop'` that becomes a **terminating error even when the
executable exited 0**.

So this looks like a reasonable existence check and is a landmine:

```powershell
$ErrorActionPreference = 'Stop'

docker network inspect $name 2>$null | Out-Null   # throws if the network is absent
if ($LASTEXITCODE -eq 0) { ... }                  # never reached
```

`docker network inspect` writes "network not found" to stderr and exits 1. The script
dies on the line that was supposed to detect that condition.

**Fix: wrap the call in a function and relax the preference inside it.** Assigning
`$ErrorActionPreference` in a function body creates a function-scoped copy, so the
caller keeps `Stop`.

```powershell
function Test-DockerNetworkExists {
    param([Parameter(Mandatory)][string]$Name)

    $ErrorActionPreference = 'Continue'   # function-scoped; caller unaffected
    $output = docker network ls --filter "name=^$Name$" --format '{{.Name}}' 2>&1
    if ($LASTEXITCODE -ne 0) { throw "docker network ls failed: $output" }
    return (@($output) -contains $Name)
}
```

Two rules follow:

1. **Never redirect a native command's stderr in a script that runs under `Stop`**
   unless it is inside a wrapper like the above.
2. **Prefer a command that exits 0 on the "not found" case.** `docker network ls
   --filter` beats `docker network inspect` precisely because absence is an empty
   result rather than an error. Reach for the query form before the assert form.

Also note `-ErrorAction SilentlyContinue` suppresses error *output* but the cmdlet
failure still propagates. To make a failure genuinely non-fatal:

```powershell
try { Some-Cmdlet -ErrorAction Stop } catch { }
```

---

## Keep Scripts ASCII-Only

5.1 reads a `.ps1` as the system ANSI codepage unless the file has a UTF-8 BOM. A file
written as UTF-8 without a BOM — which is what most editors and every heredoc produce —
renders every non-ASCII character as mojibake:

```
    .env already exists â€" leaving it untouched.
```

Do not fix this by adding a BOM. Just keep script *source* ASCII: `-` not `—`, `...`
not `…`, `"` not `"`. Markdown and YAML are read as UTF-8 by their consumers and are
unaffected — this rule is about `.ps1` only.

Catch it in CI:

```bash
grep -nP '[^\x00-\x7F]' scripts/*.ps1 && exit 1 || true
```

---

## Script Structure

Shared helpers in `scripts/common.ps1`, dot-sourced and never executed:

```powershell
. "$PSScriptRoot\common.ps1"
```

Use `$PSScriptRoot`, never a relative path — it makes the script runnable from any
working directory. Where a script must operate on the repo root, resolve it and
`Push-Location` / `Pop-Location` in a `finally` so the caller's location survives an
error.

**Constrain verbs with `ValidateSet`** rather than validating inside a `switch`. The
shell then tab-completes them and rejects a typo before any work happens:

```powershell
param(
    [Parameter(Mandatory, Position = 0)]
    [ValidateSet('up', 'down', 'restart', 'logs')]
    [string]$Command
)
```

Every script gets `$ErrorActionPreference = 'Stop'` and a comment-based help block with
`.SYNOPSIS`, `.DESCRIPTION`, and at least one `.EXAMPLE`. `Get-Help` then works, which
is the difference between a script someone else can use and one they have to read.

---

## Make Setup Scripts Idempotent

A bootstrap script will be run more than once, usually by someone unsure whether the
first run worked. Every step checks before acting and says which it did:

```powershell
foreach ($directory in $directories) {
    if (Test-Path -LiteralPath $directory) {
        Write-Skip "exists   $directory"
    } else {
        New-Item -ItemType Directory -Path $directory -Force | Out-Null
        Write-Ok "created  $directory"
    }
}
```

Re-running should be boring and obviously safe. Prove it by running the script twice
and confirming the second run reports no changes — that is the test.

Never use `New-Item -Force` on a *file* to mean "create if missing". It truncates an
existing file. Use `if (-not (Test-Path $path)) { New-Item ... }`.

---

## Failing Usefully

A thrown message is the entire user interface at the moment something breaks. State
what is wrong, why it matters, and the next action:

```powershell
throw @'
TS_AUTHKEY is empty in .env.

The sidecar cannot authenticate, so it crash-loops, and the service becomes
unreachable even though the container is running.

  1. Open https://login.tailscale.com/admin/settings/keys
  2. Generate a key that is REUSABLE and NOT ephemeral.
  3. Paste it as TS_AUTHKEY in .env, then run this command again.
'@
```

Fail fast on a precondition you know makes the outcome useless. Handing back a stack
that looks up and does not serve is worse than refusing to start.

Use a single-quoted here-string (`@'...'@`) so `$` and backticks stay literal. The
closing `'@` must be at column zero.

---

## Never Do

- Never `Read-Host`, `Get-Credential`, `Out-GridView`, or `pause` in a script that CI
  or an agent might run. They block forever with no output.
- Never redirect native stderr under `$ErrorActionPreference = 'Stop'` outside a
  wrapper function.
- Never rely on `Set-Content` / `Add-Content` default encoding for a file another tool
  reads. Pass `-Encoding utf8` explicitly.
- Never put a non-ASCII character in a `.ps1`.
- Never assume PowerShell 7 syntax is available.

---

## Related

- [Code Style & Conventions](code-style.md)
- [Docker & Compose](docker-compose.md)
- [GitHub Actions](github-actions.md)

---
*Maintained by paurodriguez0220 · Last updated: 2026-08-24*
*Standards: https://github.com/paurodriguez0220/standards-docs*
