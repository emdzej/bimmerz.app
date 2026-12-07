# PROBE — developer guide

Source: [github.com/emdzej/probe](https://github.com/emdzej/probe), a pnpm + turbo monorepo. Free software under the
[AGPL-3.0](https://www.gnu.org/licenses/agpl-3.0.html), with a
[commercial licence](https://github.com/emdzej/probe/blob/main/COMMERCIAL.md) for uses it doesn't fit.

## Build

```sh
git clone https://github.com/emdzej/probe.git && cd probe
pnpm install && pnpm build && pnpm test
pnpm --filter @emdzej/probe-web dev        # the web app on http://localhost:5180
```

`native/` holds the C VMs as git submodules (`ediabas`, `inpa`); the web app and CLI don't need them. To build the
WASM VMs too: `git submodule update --init` (needs llvm and wasi-libc).

## Layout

- `apps/web` — the web app: a shell with lazy modules (Diagnose = INPA, Code = NCS, Flash = NFS, Tune) and
  utilities.
- `apps/cli` — the `probe` command.
- `packages/<group>/*`, published as `@emdzej/probe-<group>-<name>`: `core` (logger, theme, session/broker, …),
  `ediabas` (BEST/2 VM and interfaces), `inpa` (IPO VM, compiler, decompiler, patcher), `ncs`, `nfs`, `tune`.

File access goes through [csfs](https://github.com/emdzej/csfs): local folders and OPFS through `csfs-fsa`, remote
trees through `csfs-http`, always case-insensitive.

## The `probe` command

```sh
probe <group> --help
```

| Group | Commands |
|---|---|
| `ediabas` | `jobs`, `job`, `tables`, `table`, `info`, `run`, `decompile`, `explore`, `simulator`, `gateway`, `serve`, `interfaces`, `configure`, `docs` |
| `inpa` | `run`, `compile`, `decompile`, `edit` (a TUI for an IPO's constants), `patch` (create or apply `.patch.yaml`) |
| `ncs` | `patch` (`.ncsxpatch.yaml` ↔ `.MAN`) |
| `nfs` | `plan`, `check`, `backup`, `flash` (dry run by default), `verify`, `run`, `configure` |
| `data` | `manifest <dir>`: write `csfs-manifest.json` so the web app can read the tree over HTTP |

## Hosting a data folder

```sh
probe data manifest /srv/bmw          # writes /srv/bmw/csfs-manifest.json
```

Serve the folder with CORS (`Access-Control-Allow-Origin`) and HTTPS, then open
`https://probe.bimmerz.app/?data=https://your.server/bmw/`. Regenerate the manifest when the tree changes.

## A deployment of your own

`PROBE_DATA_URL` at build time fixes the data folder (no data picker). The Support button needs `VITE_ALIAS_URL`
and `VITE_ALIAS_KEY`; without them it isn't shown. The licence requires offering your changes' source to your users
(section 13); the header's source link does that for the original.

## Rules of the repo

No BMW data in it: no IPOs, SGBDs, coding data, firmware or dumps, not even in tests (they build synthetic files).
More in [AGENTS.md](https://github.com/emdzej/probe/blob/main/AGENTS.md).
