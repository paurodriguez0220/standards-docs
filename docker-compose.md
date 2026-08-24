## Purpose

How I structure Docker Compose projects — self-hosted services, homelab
infrastructure, and local development stacks. Distilled from `home-infra`.

Applies when a project's deliverable *is* the configuration, rather than code that
happens to ship in a container.

---

## Repo Layout

One folder per service. A root manifest that composes them.

```
├── docker-compose.yml              project name + include list, no services
├── .env                           gitignored; every host-specific value
├── .env.example                   the contract; every variable, no secrets
├── services/
│   ├── <name>/compose.yaml        self-sufficient
│   └── <name>/compose.*.yaml      host-specific overrides, applied with -f
├── scripts/
│   ├── bootstrap.ps1              idempotent first-run setup
│   └── <name>.ps1                 task runner
└── docs/decisions/                ADRs
```

The root file holds no services:

```yaml
name: home-infra

include:
  - services/jellyfin/compose.yaml
  - services/homeassistant/compose.yaml
```

Adding a service is a folder plus one line. The diff is purely additive, which makes
it trivial to review and impossible to break a working service by accident.

Requires Compose v2.20+ for top-level `include`. State that in the README under
dependencies — an older Compose cannot read the root file at all.

Relative paths inside an included file resolve against **that file's** directory, so
`./config/serve.json` works whether the file is included or run directly.

---

## Shared Network: External, Not Compose-Managed

Declare the shared network `external: true` in every service file and create it in the
bootstrap script:

```yaml
networks:
  homelab:
    external: true
    name: ${DOCKER_NETWORK:-homelab}
```

Two reasons, both load-bearing:

1. **Each service file stands alone.** `docker compose --env-file .env -f
   services/<name>/compose.yaml up` works, so one service can be debugged without the
   rest of the stack.
2. **The network survives `docker compose down`.** A Compose-managed network is removed
   with the project, which breaks every other service still attached to it.

Services talk to each other by container name or network alias on that network. **Never
publish a host port for traffic that stays inside Docker.** A published port is an entry
point from outside; anything else is internal.

---

## Pin Every Image Tag

```yaml
image: jellyfin/jellyfin:10.11.11     # yes
image: jellyfin/jellyfin:latest       # no
image: jellyfin/jellyfin              # no
```

`latest` means the stack silently changes underneath you and a rebuild is not
reproducible. Version bumps are a deliberate, reviewed commit — which also gives you a
single revert when a bump breaks playback.

Put the tag in `.env` (`JELLYFIN_IMAGE_TAG=10.11.11`) so the bump is a one-line diff and
the current version is greppable in one place.

Check what "stable" actually means before pinning. Tags ordered by last-updated are
often nightlies and release candidates; a project's newest tag is frequently not its
newest *release*.

---

## Everything Host-Specific Lives in .env

**The rule: a committed file contains no host-specific value. Only `${VAR}`.**

Paths, ports, hostnames, UIDs, timezones. If you type `C:/` or `/volume1/` into a
compose file, that is the bug. The payoff is that moving hosts is a config swap:

```dotenv
# --- Host paths: the ONLY block that changes when moving hosts ---
CONFIG_ROOT=C:/HomeInfra/config
MEDIA_ROOT=C:/HomeInfra/media
```

Group `.env.example` so the migration boundary is visible, and comment *why* a variable
exists rather than restating its name. Use forward slashes even on Windows.

`.env.example` is the contract. **Every `${VAR}` a compose file references must be
declared there**, and CI enforces it (below). Provide defaults in compose for anything
genuinely optional — `${PORT:-8096}` — and leave them out of compose for anything that
must be set deliberately.

### Secrets

`.env` is gitignored; `.env.example` carries the key with an empty value and a comment
saying where to obtain one. Watch the negation, because `.env.example` matches `.env.*`:

```gitignore
.env
.env.*
!.env.example
*.key
*.pem
```

Before the first commit on any config repo, verify it directly:

```bash
git check-ignore -v .env
git diff --cached --name-only | grep -Ei '(^|/)\.env$|\.key$|\.pem$'
```

Prefer a runtime-expanded placeholder over a real value in any committed config. A
sidecar config that references `${TS_CERT_DOMAIN}`, expanded by the container itself,
stays safe to commit and host-neutral at the same time.

---

## Bind Mounts Over Named Volumes

For self-hosted infrastructure, bind mount to a path under `${CONFIG_ROOT}`:

```yaml
volumes:
  - ${CONFIG_ROOT}/<name>:/config
  - ${MEDIA_ROOT}:/media:ro
```

Named volumes hide data inside the Docker VM, where backup and inspection both require
Docker to be healthy. Bind mounts are ordinary files: backup is a copy, migration is a
copy, and inspecting what a service wrote needs no `docker` command.

**Mount read-only wherever the service does not need to write.** `:ro` documents intent
and turns a bug into an error — and a `touch` inside the container is a one-line test
that the intent actually holds.

Know which paths are state and which are disposable. Document it, because it is what a
migration runbook needs:

| Path | Losing it means |
| --- | --- |
| `/config` | Re-running setup |
| `/cache` | Nothing. Regenerated. |

---

## Host-Specific Capabilities Belong in an Override File

A `devices:` entry pointing at a path that does not exist fails at container start. So
never put a host-dependent capability in the base file:

```yaml
# services/jellyfin/compose.hwaccel.yaml — LINUX HOSTS ONLY
services:
  jellyfin:
    devices:
      - /dev/dri:/dev/dri
```

```bash
docker compose -f docker-compose.yml \
               -f services/jellyfin/compose.hwaccel.yaml up -d
```

An env flag like `HWACCEL_ENABLED=false` cannot do this — Compose has no conditional
for a whole key. The override file both works and documents the capability for the host
that will have it.

---

## What "Green" Means With No Test Suite

A config repo has no `dotnet test`, so define the equivalent explicitly and put it in
`CLAUDE.md`. Three levels, all of them required:

**1. It renders.** Catches typos and undeclared variables. This is the CI job:

```yaml
- run: cp .env.example .env
- run: docker compose config --quiet
- run: docker compose --env-file .env -f services/<name>/compose.yaml config --quiet
- run: docker compose -f docker-compose.yml -f services/<name>/compose.override.yaml config --quiet
```

Rendering against the committed `.env.example` is what enforces that every referenced
variable is declared.

**2. It comes up, and stays up.** `docker compose ps` shows running, and
`docker inspect -f '{{.RestartCount}}'` is not climbing. A container that restarts every
30 seconds reports "Up" in between.

**3. It answers from outside the container.** The one that gets skipped, and the one that
matters:

```bash
curl http://localhost:8096/health          # from the host
docker exec <name> curl 127.0.0.1:8096/...  # NOT sufficient
```

A healthcheck runs *inside* the network namespace. It can stay green while the service is
unreachable from anywhere else — which is exactly the failure mode of a shared-namespace
sidecar whose sidecar restarted. **A green healthcheck is not evidence of
reachability.** Verify from the host, and verify persistence with a `down` / `up` cycle
that confirms identity or state survived.

---

## Sidecars That Share a Network Namespace

`network_mode: service:<other>` puts two containers in one namespace. Useful for
attaching a VPN or proxy to a service without a reverse proxy. The costs are real and
worth accepting deliberately:

- The dependent service **must not declare `ports:` or `networks:`**. Compose rejects
  both. They move to the sidecar, which reads like an omission — comment it in place.
- **The dependent service does not follow the sidecar into a new namespace when the
  sidecar restarts.** It keeps serving in the old, now-unpublished namespace: healthy
  internally, dark from outside. Recreate both together; never restart the sidecar
  alone. Have the task runner's `restart` verb do `down` then `up`.
- Availability is coupled to the sidecar's lifecycle. Fail fast in the task runner on a
  missing precondition (an absent auth key) rather than letting the sidecar crash-loop
  into the state above.

Write this in an ADR with the measured symptoms, not the predicted ones. It is the kind
of behaviour that is rediscovered from scratch every time it is not written down.

---

## Never Do

- Never use `latest` or an unpinned tag.
- Never commit `.env` or any file containing a real credential.
- Never put a host path, IP, or hostname in a committed file.
- Never reference `${VAR}` from a compose file without declaring it in `.env.example`.
- Never publish a host port for container-to-container traffic.
- Never run `docker compose down -v`, `docker volume prune`, or `docker system prune` on
  an infrastructure host without knowing exactly what holds state.
- Never have one service's compose file reference another's. They meet on the network.
- Never claim a stack works on the strength of `docker compose ps` alone.

---

## Related

- [PowerShell](powershell.md)
- [GitHub Actions](github-actions.md)
- [Security Practices](security.md)
- [Documentation](documentation.md)

---
*Maintained by paurodriguez0220 · Last updated: 2026-08-24*
*Standards: https://github.com/paurodriguez0220/standards-docs*
