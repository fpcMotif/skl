# 🤖 Agent Configurations & Discovery

`skl` supports 79 agent environments (see `AGENTS` in `src/agents.blood`). It evaluates the local filesystem and environment variables to detect installed agents, routing and linking skills dynamically.

This repository is a Blood rewrite of [alexastrum/skl](https://github.com/alexastrum/skl), the Go port of the TypeScript `skills` npm package. We track that package (vercel-labs/skills v1.9.1) command for command, flag for flag, and platform for platform, except Windows. The skl version mirrors the tracked upstream release with the major version set to 0 (skills 1.9.1 is skl 0.9.1). When you sync with a new upstream release, change `version` in `package.blood` and `VERSION` in `src/types.blood` together; no test catches a mismatch. The intentional divergences are listed at the end of this file; everything else should match upstream byte for byte where output is compared (lockfiles, diagnostics, `--json`).

### Antigravity mapping

* Project installs go to `.agents/skills/` like every other universal agent.
* Global installs go to `~/.gemini/config/skills/` (`reads_canonical: false`, upstream #2566). Antigravity does not read `~/.agents/skills`, so the global canonical copy is linked into `~/.gemini/config/skills/<skill>`.
* Detection accepts either `~/.gemini/config` (original IDE) or `~/.gemini/antigravity` (2.0). Upstream checks only `~/.gemini/antigravity`.
* `antigravity-cli` is a separate agent with the same folders. It is detected via `~/.gemini/antigravity-cli` on disk.

IMPORTANT: ONLY WHEN EDITING README.md or human docs (eg --help) run /humanizer skill.

## Working on the code

All source is in `src/`, in one flat namespace called `skl`. A test file sits next to the file it covers and ends in `_tests.blood`. `package.blood` pins the compiler to Blood 0.0.21, and there are no package dependencies.

```bash
blood test                               # inner loop: tests plus the code they reach
blood check && blood lint                # before you finish
blood build skl.main -o build/skl        # the binary (create build/ first)
```

A few rules keep the CLI fast and small. Measure before you change one of them:

* Installs, copies, and `list` run on `FS_LANES` (4) tasks. More made installs slower.
* Don't hold the contents of a whole folder in memory. `skill_folder_hash` reuses one buffer for every file, and it and the copy code in `src/installer_copy.blood` read large files in pieces.
* Network access goes through the `Http` service in `src/http.blood`, which runs the system `curl` and passes its options on stdin so tokens never show up in the process list. `Http.send` makes several requests with one `curl`. `Http.stream` hands the first response to a callback as it arrives.

## ⚡ Discovery Mechanics

`skl` detects agents via project folders (e.g., `.cursor`, `.claude`, `.zed`) or home and config directories (`$HOME`, `XDG_CONFIG_HOME`, `APPDATA`, agent-specific `*_HOME` variables). Each `AgentDef` in `src/agents.blood` has a `detect` field: a list of paths separated by `|`, where `~/` is the home directory, `@/` the config directory, and `./` the project. An agent counts as installed when any of its paths exists. `agent_installed` handles the two exceptions: Eve needs an `agent` folder and an `eve` dependency in `package.json`, and Zed has extra locations. `detect_installed_agents` walks the table in upstream order, and the `universal` pseudo-agent never matches because its `detect` field is empty:

```blood
pub fn detect_installed_agents(cwd: str) -> Vec<str> needs { App, std.sys.Fs } {
    let out: Vec<str> = []
    for i in 0..AGENTS.len() { if agent_installed(i, cwd) { out.push(AGENTS[i].key.clone()) } }
    out
}
```

`detect_agent` in `src/detect_agent.blood` is a different question: which agent is running `skl` right now (a port of `@vercel/detect-agent`). It reads environment variables such as `CLAUDECODE`, `CODEX_THREAD_ID`, `CURSOR_AGENT`, `GEMINI_CLI`, and `ANTIGRAVITY_AGENT`. When it finds one, `add` runs non-interactively and targets that agent.

## 🔗 Symlink Routing

The canonical skill directory is `.agents/skills` in a project and `~/.agents/skills` globally (`canonical_skills_dir` in `src/config.blood`; `skl config set canonicalDir.{project,global}` overrides either). Skills are copied there once and linked into each agent folder with relative symlinks. Agents whose folder already is the canonical directory get no link.

```mermaid
graph TD
    A[skl add] --> B{Scope?}

    B -->|Global: -g / --global| C1[Canonical base: ~/.agents/skills]
    B -->|Project: default| C2[Canonical base: .agents/skills]

    C1 --> D1[Copy files to ~/.agents/skills/my-skill]
    C2 --> D2[Copy files to .agents/skills/my-skill]

    D1 --> E1{"reads_canonical?"}
    D2 --> E2{"dir == .agents/skills?"}

    E1 -->|Yes: codex, cline, zed, ...| F1[No link needed]
    E1 -->|No: claude-code| F2["~/.claude/skills/my-skill -> ../../.agents/skills/my-skill"]
    E1 -->|No: antigravity| F3["~/.gemini/config/skills/my-skill -> ../../../.agents/skills/my-skill"]

    E2 -->|Yes: antigravity, codex, cursor, ...| H1[No link needed]
    E2 -->|No: claude-code| H2[".claude/skills/my-skill -> ../../.agents/skills/my-skill"]
```

`--copy` replaces every link with an independent copy and records `installMode: "copy"` in the lockfile, so `update` and `install` keep copying. When all targets share one directory (or all are Eve subagents) the default mode is already copy, matching upstream (`default_install_mode` in `src/installer.blood`).

## 📦 GitHub downloads and the repository cache

`download_repo_tarball` in `src/repo_fetch.blood` is the first thing tried for a GitHub source. It returns nothing whenever it is unsure, and the caller then uses the skills.sh snapshot or `git`.

```mermaid
flowchart TD
    A[GitHub source] --> B{Kept copy intact?}
    B -->|No| C[Download the archive and unpack it while it arrives]
    B -->|Yes| D{Checked recently enough?}
    D -->|Yes| E[Use the kept copy, no request]
    D -->|No| F[Ask ls-refs and send a conditional download together]
    F -->|Same commit, or HTTP 304| E2[Use the kept copy]
    F -->|Changed| G[Unpack the new archive]
    C -->|Anything unusual| H[Fall back to the snapshot or git]
```

* **Recently enough** means the last 300 seconds, or `SKL_CACHE_SECONDS`. `update` and `check` call `App.set_fresh_since` when they start, so they never trust a check made before they began. Keep it that way: a stale answer from `update` is a bug.
* A ref that is the full hash of the kept commit is always recent enough, since it can't change.
* **Intact** means the file count, the total size, and the commit marker match what was written (`rc_snapshot` in `src/repo_cache.blood`).
* **Unusual** covers submodules, Git attributes that change file contents, names that collide on this file system, links with files below them, and archives that end early. The checks are in `src/archive_repo.blood`. If you relax one, the result can differ from a real clone.
* Never write into a kept copy. Its `temp_dir` is empty, so `cleanup_source` leaves it alone.
* A missing repository is remembered for a day, and so is one over 8 MB from an owner with skills.sh snapshots. Later runs go straight to the fallback.

## 🛠️ Platforms and CI

`skl` finds home and config directories at runtime:
*   **Linux and macOS**: `$XDG_CONFIG_HOME`, or `~/.config` when it is unset. Antigravity uses `~/.gemini/config` and `~/.gemini/antigravity`.
*   **Windows**: not supported. The Go version's directory junctions and `.exe` builds were not ported.

`.github/workflows/ci.yml` installs the pinned Blood release, then checks, tests, and builds on both platforms:
```yaml
strategy:
  matrix:
    os: [ubuntu-latest, macos-latest]
```

Tests are hermetic. `test_root` in `src/testkit_tests.blood` makes a temporary directory, `test_boot` points `HOME` and `TMPDIR` into it and passes only the environment variables the test names, and `Http.Fake` answers requests from a list. Tests never touch the network. They use local `git init` repositories and fake `git` and `ntn` scripts instead.

This fork publishes no release binaries, so there is nothing to sign or unblock. Build from source as [README.md](README.md#building-from-source) describes.

## 🔀 Intentional divergences from upstream

Do not "fix" these back to upstream behavior without updating this list.

| Area | Upstream (v1.9.1) | `skl` | Where |
| :--- | :--- | :--- | :--- |
| Antigravity install detection | Only `~/.gemini/antigravity` marks Antigravity as installed. | `~/.gemini/config` or `~/.gemini/antigravity` does. | `agents.blood` (the `antigravity` row) |
| Terminal escape stripping | `CONTROL_RE` leaves a lone `ESC` (0x1b) in place. | `strip_terminal_escapes` also removes a lone `ESC`, since it can still start a sequence in the terminal that prints it. | `text.blood` |
| Tar archives | `download-source` silently skips symlink and hardlink entries. | `extract_tar` rejects the archive with a diagnostic. | `archive_tar.blood` |
| `git` missing | The clone fails. | For public GitHub HTTPS sources, `-y` / `--yes` downloads the repository ZIP archive instead (`fsrc_zip`). Without `-y` the error says how. | `fetch.blood` |
| GitHub sources | Tries skills.sh snapshots for a few owners, then clones with `git`. | Downloads the repository archive first and keeps the unpacked copy. The notices about the GitHub API rate limit appear only when that fails. | `repo_fetch.blood`, `repo_cache.blood` |
| Telemetry | Sends anonymous usage telemetry (opt-out). | None. No network call except the ones the command needs. | n/a |
| Security audit | Runs a security audit after install and records the result in the lock. | Not ported. `security` is always `null` in `--json` output. | `add_text.blood` |
| Post-install prompt | `add` offers to run `find` for related skills. | Not ported (it would trigger a network call). | n/a |
| `config` command | Not present. | `skl config set|get canonicalDir.global|canonicalDir.project` writes `$XDG_CONFIG_HOME/skills/config.json`. | `config.blood` |
| No agent detected | `add` offers all agents with `-y`, or prompts. | Same, and it also prints the agy-cli tip (`ad_suggest_agy`). `--agent universal` always means the canonical directory. | `add.blood`, `add_ask.blood` |

Known differences from the Go version:

*   Network access needs `curl`. Blood's own TLS library is marked as not ready for production.
*   The first try at a missing or private repository is about 0.8 s slower, because the archive request fails before `git` runs.
*   Error text can differ for damaged archives, failed downloads, and some malformed YAML. When a skill folder can't be removed, the warning says `unlinkat` where Go says `openfdat`.
*   Files whose names are not valid UTF-8 are skipped.

Known approximations rather than divergences:

*   Lock v2 hashes (`skill_folder_hash`, `hash_skill_files`, upstream #2685) sort paths by UTF-8 byte order and match upstream identically. Legacy lock v1 migration (`legacy_folder_hash`) and the `add` skill picker sort with `collate_cmp` in `src/hash_collate.blood`, a compact form of the root collation the Go version used, while upstream uses Node's `localeCompare`. ASCII paths are meant to sort the same. Non-ASCII names can sort differently: Han characters go by code point within a block instead of radical-stroke order, and characters missing from the table, such as newer emoji, sort after the letters. `src/hash_collate_tests.blood` pins examples. Paths that collate equal (NFC and NFD spellings, for example) fall back to byte order; upstream keeps directory read order for them.
*   JSON lone surrogates decode to U+FFFD, the default in `std.json`.
*   Lockfile entries (`skills-lock.json` and `.skill-lock.json`) serialize fields in a fixed order (`computedHash` before `skillName` in project locks, matching upstream for git/github/local/download installs), so well-known `skillName`, download global fields, and backfilled `commit`/`via` keys can appear in a different position than upstream's object-spread order while carrying identical JSON content.
