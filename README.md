# c4mp

**C4MP: your crew, your map, your plan, in one camp.**

c4mp puts your plan, your code and your tasks in one zoomable map. Move from the whole system down to a single
function in three views: Architecture, User flow (IO) and Storage. Link board tasks to the parts they touch, and play
step-by-step simulations of how a request moves through the system. c4mp reads your code, so the map also shows where
the code has drifted from the plan. AI agents get code-query tools over MCP. One binary, no account; `c4mp serve`
shows the live map in your browser.

This repo holds the downloads (see [Releases](https://github.com/tgsoon2002/c4mp-releases/releases)). The source is
open (Apache-2.0) at **[tgsoon2002/c4mp](https://github.com/tgsoon2002/c4mp)**. Try the
**[live demo](https://tgsoon2002.github.io/c4mp/)** in your browser.

## Install

macOS or Linux (Intel Mac, Apple Silicon Mac, Linux x64):

```sh
curl -fsSL https://github.com/tgsoon2002/c4mp-releases/releases/latest/download/install.sh | sh
```

Windows x64 (PowerShell):

```powershell
irm https://github.com/tgsoon2002/c4mp-releases/releases/latest/download/install.ps1 | iex
```

Homebrew (macOS, Linux x64):

```sh
brew install tgsoon2002/c4mp/c4mp
```

Scoop (Windows):

```powershell
scoop bucket add c4mp https://github.com/tgsoon2002/scoop-c4mp
scoop install c4mp
```

The install script downloads the binary for your machine, checks it against `SHA256SUMS`, and runs `c4mp install`.
That copies it to `~/.local/bin`, finds an older copy and offers to back it up, and asks before it adds that folder to
your PATH. It never uses sudo. Open a new terminal, then run `c4mp --version`.

A pinned version:

```sh
curl -fsSL https://github.com/tgsoon2002/c4mp-releases/releases/latest/download/install.sh | C4MP_VERSION=0.15.0 sh
```

Extra arguments go to `c4mp install`, for example `... | sh -s -- --yes` (no questions) or `--no-path`.

Manual download: take the file for your system from the latest release (`c4mp-<version>-darwin-arm64`,
`-darwin-x64`, `-linux-x64`, `-windows-x64.exe`) and `SHA256SUMS`. In the download folder:

```sh
grep darwin-arm64 SHA256SUMS | shasum -a 256 -c      # use the name of your file; Linux: sha256sum -c
chmod +x ./c4mp-0.15.0-darwin-arm64
./c4mp-0.15.0-darwin-arm64 install
```

The VS Code extension is on the [Visual Studio Marketplace](https://marketplace.visualstudio.com/items?itemName=tgsoon2002.c4mp): search for **C4MP** in the Extensions view. Install
`c4mp` first. Each release also carries the same extension as `c4mp-vscode-<version>.vsix`; install that file with
`code --install-extension c4mp-vscode-<version>.vsix`.

There is also a zip (`c4mp_<version>_<stamp>.zip`) that needs Node 20 or newer. Each release carries
`THIRD-PARTY-NOTICES.txt` and `LICENSE`.

## Coming from c4pm

c4mp is the new name of c4pm (releases up to 0.9.1 were called c4pm). This repo was renamed from `c4pm-releases`; the
old links and install commands still work. The `c4pm` command stays as an alias for two versions, repos that have a
`.c4pm/` folder are still read (`c4mp migrate` moves it to `.c4mp/`), and the old `C4PM_*` install variables still
work (the `C4MP_*` name wins). Homebrew users: `brew update && brew upgrade` moves you from `c4pm` to `c4mp`.

## First 5 minutes

```sh
cd your-repo
c4mp init                     # creates the .c4mp/ folder (works without git, safe to repeat)
c4mp serve                    # the live map in your browser; `c4mp serve --link` prints its link again
```

`c4mp` reads TypeScript by default. For other languages add `--lang`, for example `--lang typescript,python`.
Languages read: typescript (and JavaScript), python, rust, csharp, php, cpp, swift. Go, Java, Ruby, C and Shell need a language
pack (see [Languages](https://github.com/tgsoon2002/c4mp#languages)).

For AI agents:

```sh
c4mp guide ai                                    # how an agent uses c4mp
c4mp guide ai --skill --out ~/.claude/skills/c4mp/SKILL.md      # a Claude Code skill file
```

To give an AI client the code-query tools (find, show, outline, deps, calls, callers) over MCP, add this to its
`.mcp.json`:

```json
{"mcpServers":{"c4mp":{"command":"c4mp","args":["mcp","--repo","."]}}}
```

Other guides: `c4mp guide c4` (the plan format), `c4mp guide board`. `c4mp --help` lists every command.

## What you will see

- Four zoom levels, C1 to C4: system context, containers, components, then files and functions.
- Three views of the same code: Architecture, IO and Storage.
- Plan vs code: planned parts, done parts, stubs, and code nobody planned (`c4mp check`).
- Boards for tasks, features, issues and bugs, kept in the repo next to the plan.
- Simulations: ordered steps or journeys that light up boxes and arrows on the map, with a sequence diagram.

## Limits and warnings

- No Linux arm64 binary (the parser library has no prebuilt file for it).
- The binaries are not signed. macOS blocks a binary downloaded with a browser. The install script, curl and Homebrew
  do not trigger this. If you downloaded in a browser, run `xattr -d com.apple.quarantine <file>`. Windows SmartScreen
  may warn about the unsigned `.exe`.
- The Windows build is built on macOS and not yet tested on a Windows machine; please open an issue if anything goes wrong on Windows.
- Each binary is about 115 to 142 MB.

## Licence

From 0.11.0, c4mp is open source under the Apache License 2.0 (see `LICENSE`); the plan standard is under CC BY 4.0.
Releases up to 0.9.1 (named c4pm) were published under FSL-1.1-MIT and keep the licence they shipped with. "C4MP" and
the C4MP logo are trademarks; see TRADEMARKS.md in the source repo. Copyright 2026 Kien Nguyen.

## Help C4MP grow

New languages and color themes are welcome:
[CONTRIBUTING.md](https://github.com/tgsoon2002/c4mp/blob/main/CONTRIBUTING.md) shows how to add one.

## Feedback

Found a bug or have an idea? Open an issue in [tgsoon2002/c4mp](https://github.com/tgsoon2002/c4mp/issues).
