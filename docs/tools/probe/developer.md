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
| `nfs` | `plan`, `check`, `backup`, `flash` (dry run by default), `verify`, `run`, `configure`; `directmode` (raw DS2); `bootmode` `probe`, `read`, `write` (MS42/MS43, C167 BSL) and `bootmode tv probe`, `read`, `write` (the C165 TV tuner module) |
| `data` | `bundle <out> <sources...>`: merge installs and SP-Daten sets into one minimal folder (with its manifest); `manifest <dir>`: write `csfs-manifest.json` for an existing tree |

### Bootmode on the TV tuner module

`probe nfs bootmode tv` reads and writes the C165 TV tuner module's 256 KB flash through its boot loader. The
default link is split: `--bus` is the I-Bus adapter, which sends, and `--rx` is a TTL adapter on C165 pin 20, which
receives.

```sh
probe nfs bootmode tv probe --bus /dev/cu.usbserial-BUS --rx /dev/cu.usbserial-TTL --id
probe nfs bootmode tv read  --bus … --rx … -o dump-1.bin
probe nfs bootmode tv write --bus … --rx … -i new.bin --current dump-1.bin --yes
```

Each run needs a fresh power-up with the boot pad shorted through the first byte. The whole story (why the module's
bus chip blocks the replies, the memory map, the stubs and how they're checked on an emulated C166) is in the
repo's [`docs/bootmode-c165-tv.md`](https://github.com/emdzej/probe/blob/main/docs/bootmode-c165-tv.md).

## Hosting a data folder

```sh
probe data bundle /srv/bmw ~/BMW/install ~/BMW/E46_v74 E39_v70.zip   # a minimal bundle, manifest included
probe data bundle /srv/bmw ~/BMW/install --dry-run                   # only show what it would keep and leave out
probe data manifest /srv/bmw                                         # or: describe a tree you already have
```

`bundle` reads its sources and writes a new folder (it refuses a non-empty one); `--report <file>` saves the full
plan as JSON, `--no-manifest` skips the manifest.

Serve the folder with CORS (`Access-Control-Allow-Origin`) and HTTPS, then open
`https://probe.bimmerz.app/?data=https://your.server/bmw/`. Regenerate the manifest when the tree changes.

Or host one zip: `cd /srv/bmw && zip -r ../bmw.zip .`, serve it and link `?data=https://your.server/bmw.zip`. No
manifest: PROBE reads the zip's central directory and then single entries by HTTP `Range`. The host must answer
ranges with `206` (most static hosts and CDNs do) and, cross-origin, send `Access-Control-Allow-Origin` and
`Access-Control-Expose-Headers: Content-Length, Content-Range`.

## A deployment of your own

`PROBE_DATA_URL` at build time fixes the data folder (no data picker). The Support button needs `VITE_ALIAS_URL`
and `VITE_ALIAS_KEY`; without them it isn't shown. The licence requires offering your changes' source to your users
(section 13); the header's source link does that for the original.

## Rules of the repo

No BMW data in it: no IPOs, SGBDs, coding data, firmware or dumps, not even in tests (they build synthetic files).
More in [AGENTS.md](https://github.com/emdzej/probe/blob/main/AGENTS.md).
