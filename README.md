# dsh-arr

Media discovery and video tagging plugins for DeepSeek Harness.

| Package | Purpose | Tools |
|---|---|---|
| [`dsh-tool-gazelle`](./dsh-tool-gazelle) | Tracker-agnostic Gazelle music ontology & growing SQLite graph | `gazelle_music` (rate-limited, optional read-only Prowlarr DB key fallback) |
| [`dsh-tool-prowlarr`](./dsh-tool-prowlarr) | Prowlarr indexer search bridge (use-case agnostic) | `prowlarr_indexers` / `prowlarr_search`; also exports `./links` (`storeReleaseLinks`/`takeReleaseLinks`) for shared release references |
| [`dsh-tool-simkl`](./dsh-tool-simkl) | Public Simkl movies, TV & anime catalog discovery (zero user OAuth) | `simkl_catalog` (progressive disclosure: `trending`, `calendar`, `search`, `title` & recommendations, `episodes`, `random`) |
| [`dsh-tool-tag`](./dsh-tool-tag) | Long-running VLM video tagging on local files (haven-cli analyze-step parity: uniform ffmpeg frame sampling → tags + timestamped segments + `.AI.json`); session-scoped ids with host-wake on completion | `tag_video` / `tag_status` / `list_tag_jobs` / `cancel_tag_job` |

For acquisition, install [dsh-tool-download](https://github.com/openfilebot/dsh-tool-download)
separately. Resolve its optional Prowlarr peer to the same package instance
used by discovery, then pass the selected `prowlarr_search` ref to `download_file`.

Each package is an independently installable dsh bundle:

```sh
dsh plugin --profile <name> add /path/to/dsh-arr/dsh-tool-prowlarr
dsh plugin --profile <name> add /path/to/dsh-arr/dsh-tool-gazelle
dsh plugin --profile <name> add /path/to/dsh-arr/dsh-tool-simkl
```

## Development

```sh
pnpm install
pnpm run build
pnpm run typecheck
pnpm test
```
