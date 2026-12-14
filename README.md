# LinuxEnv

[![CI](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml/badge.svg)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)

[![Ubuntu](https://img.shields.io/badge/Ubuntu-E95420?logo=ubuntu&logoColor=white)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)
[![Debian](https://img.shields.io/badge/Debian-A81D33?logo=debian&logoColor=white)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)
[![Fedora](https://img.shields.io/badge/Fedora-51A2DA?logo=fedora&logoColor=white)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)
[![Arch Linux](https://img.shields.io/badge/Arch%20Linux-1793D1?logo=archlinux&logoColor=white)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)
[![Alpine](https://img.shields.io/badge/Alpine-0D597F?logo=alpinelinux&logoColor=white)](https://github.com/PeterGabaldon/LinuxEnv/actions/workflows/ci.yml)

One command turns a fresh Linux box into my preferred **zsh** command-line
environment: a modern git-aware prompt, handy interactive zsh plugins, and a set
of modern CLI tools — no reboot, no manual steps.

```sh
curl -fsSL https://sh.pgj11.com | bash
```
> -L option is important, as the request is redirected to Github

That's it. When it finishes, run `exec zsh` (or open a new terminal) and you're done.

Want only some of the tools? Use, e.g., `curl -fsSL https://sh.pgj11.com | bash -s -- --only zsh,starship,fzf`
(see [Modular install](#modular-install-pick-only-the-tools-you-want)).

## Demo

[![LinuxEnv demo](docs/demo.svg)](https://asciinema.org/a/1215756)

Click the image to play the full recording on asciinema.org.

## What gets installed

- **Shell:** `zsh`, set as the default login shell.
- **Prompt:** [Starship](https://starship.rs) — the Gruvbox Rainbow preset (the OS icon, `user@host`, directory, git,
  language/runtime versions and time as coloured powerline
  segments) wrapped in a two-line, Kali-style frame (`┌── … ` / `└─$`, with `$`
  instead of the usual arrow). Inside a repo it shows branch plus ahead/behind and
  dirty/staged status. An active Python virtualenv is always marked (like bash's
  `(.venv)`), regardless of the current directory.
- **zsh plugins:** `zsh-autosuggestions`, `fast-syntax-highlighting`, `fzf-tab`,
  and the oh-my-zsh `sudo` plugin.
- **CLI tools:** `fzf` (fuzzy finder), `zoxide` (smart `cd`), `atuin` (shell
  history), `bat` (`cat`) + bat-extras (`batman`/`batdiff`), `eza` (`ls`),
  `fd` (`find`), `ripgrep` (`grep`), `delta` (git pager), plus `tmux`, `vim`,
  `git`, and `curl`.
- **Dotfiles:** `~/.zshrc`, `~/.config/starship.toml`, `~/.tmux.conf` (tpm +
  gruvbox), `~/.vimrc` (afterglow colorscheme) plus a matching Afterglow theme for
  `bat` (`~/.config/bat/themes/`), all written from the script itself. Handy
  aliases: `ls`→`eza`, `cat`→`bat`, `man`→`batman`, `diff`→`batdiff`, and
  `cp`/`rm`/`mv` made interactive (`-i`).
- **Font:** UbuntuMono Nerd Font (so prompt/glyphs render correctly). On **WSL** (or
  any remote/SSH session) the font must be installed on the machine running the
  *terminal*, not inside Linux — see the WSL note below.

It is a **CLI-only** setup — it never touches GUI/desktop settings. Dark theme
throughout.

## Modular install: pick only the tools you want

By default everything listed above is installed. The installer is **modular**, though:
every tool is a named *component*, and you can install just a subset, even
through the one-liner. Pass options to the piped script with `bash -s --`:

```sh
# Only zsh, the Starship prompt and fzf
curl -fsSL https://sh.pgj11.com | bash -s -- --only zsh,starship,fzf

# Everything except the Nerd Font and atuin
curl -fsSL https://sh.pgj11.com | bash -s -- --skip font,atuin

# Just the modern CLI tools, without atuin
curl -fsSL https://sh.pgj11.com | bash -s -- --only cli --skip atuin

# See every component and group
curl -fsSL https://sh.pgj11.com | bash -s -- --list
```

Or use environment variables instead of options (note that the variable goes
before `bash`, not before `curl`):

```sh
curl -fsSL https://sh.pgj11.com | LINUXENV_ONLY=zsh,plugins,starship bash
curl -fsSL https://sh.pgj11.com | LINUXENV_SKIP=font bash
```

| Option | Env variable | Effect |
| --- | --- | --- |
| `--only LIST` | `LINUXENV_ONLY` | Install only these components/groups |
| `--skip LIST` | `LINUXENV_SKIP` | Leave these out (of everything, or of the `--only` set) |
| `--list` | | Print the components and groups, then exit |
| `-h`, `--help` | | Print usage, then exit |

`LIST` is comma-separated. Options override the matching environment variable.

**Components:** `zsh`, `plugins`, `starship`, `font`, `git`, `curl`, `tmux`,
`vim`, `fzf`, `zoxide`, `atuin`, `ripgrep` (or `rg`), `eza`, `delta`, `bat`,
`bat-extras`, `fd`.

**Groups:**

| Group | Components |
| --- | --- |
| `all` | everything (the default) |
| `shell` | `zsh plugins starship font` |
| `base` | `git curl tmux vim` |
| `cli` | `fzf zoxide atuin ripgrep eza delta bat bat-extras fd` |

How it behaves:

- **Each component brings its own config.** `zsh` also writes `~/.zshrc` and sets
  zsh as the default shell; `starship` writes `~/.config/starship.toml`; `tmux`
  writes `~/.tmux.conf` with tpm + gruvbox; `vim` writes `~/.vimrc` with afterglow;
  `bat` installs the Afterglow bat theme. Leave a component out and its dotfile
  isn't touched.
- **Dependencies are added for you.** If a selected component needs something
  that is missing, it is pulled in and reported: `plugins` and `tmux` add `git`
  (to clone plugins), `bat-extras` adds `bat`.
- **Bad input stops early.** An unknown component name, or a selection that ends
  up empty, aborts with an error before anything is installed.
- **Safe to combine.** The generated `~/.zshrc` only enables tools that are
  actually installed, so you can install `zsh` now and add, e.g., `--only cli`
  later; re-running is idempotent.
- The optional sudo prompt is skipped when you select only components that don't
  need the package manager (`plugins`, `font`).

## Supported systems

- **Distros:** Debian/Ubuntu (`apt`), Fedora/RHEL (`dnf`/`yum`), Arch (`pacman`),
  openSUSE (`zypper`), Alpine (`apk`).
- **Architectures:** `x86_64` and `aarch64`/`armv7` (e.g. Raspberry Pi).
- **No root?** No problem. When you run as a standard user with `sudo`
  available, the installer asks once whether to use it for the full
  system-package install — answer **yes** and you get the complete experience
  (`zsh`, `tmux`, `vim`, `git`, …); answer **no** (or run where there's no
  terminal, e.g. CI) and it falls back gracefully. In the fallback the modern
  CLI tools are installed as prebuilt release binaries dropped into
  `~/.local/bin`, and `chsh` is replaced by a guarded launcher appended to
  `~/.bashrc`/`~/.profile`. (`zsh`, `tmux`, `vim` and `git` still need a package
  manager; without root they're skipped with a warning and everything else
  proceeds.)

The script is **idempotent** (safe to re-run) and **pipe-safe**: the only prompt
it ever shows is the optional sudo request for a standard user, and only when a
real terminal is attached — with no terminal (e.g. CI) it never blocks. Any
existing dotfile is backed up to
`<file>.bak` once before being overwritten. Set `GITHUB_TOKEN` (optional) to lift
GitHub's anonymous API rate limit if you hit it while downloading release
binaries.

## What each tool does (and how to use it)

A closer look at everything the script sets up — why it's worth having, and the
one thing you need to know to start using it.

### Shell & prompt

- **`zsh`** — the shell the whole setup is built around: smarter completion,
  globbing, and prompt theming than bash. *Why:* it's the foundation the plugins
  and prompt plug into. *Usage:* it becomes your default login shell, so new
  terminals open in it — run `exec zsh` to switch immediately after installing.
- **Starship prompt** — the Gruvbox Rainbow preset (the OS icon, `user@host`, directory, git, and
  language/runtime versions as coloured powerline segments, plus the time) wrapped
  in a two-line, Kali-style frame ending in `└─$`. An active Python virtualenv is
  shown in its own segment (like bash's `(.venv)`) whenever `$VIRTUAL_ENV` is set,
  in any directory. *Why:* your git state, toolchain versions, and active venv are
  visible at a glance in a consistent gruvbox palette. *Usage:* it just appears;
  tweak it in `~/.config/starship.toml`.

### Interactive zsh plugins

- **`zsh-autosuggestions`** — suggests the rest of a command from your history as
  you type. *Why:* frequent commands become a single keystroke. *Usage:* press
  `→` (Right arrow) or `End` to accept the greyed-out suggestion.
- **`fast-syntax-highlighting`** — colours the command line as you type. *Why:*
  typos and unknown commands turn red **before** you hit Enter. *Usage:*
  automatic — green means valid, red means not found.
- **`fzf-tab`** — replaces the tab-completion menu with an `fzf` fuzzy picker.
  *Why:* completing long paths and options becomes a quick search-and-pick.
  *Usage:* press `Tab`, then type to filter and `Enter` to select.
- **`sudo` plugin** — re-runs the current/previous command with `sudo`. *Why:* no
  retyping when a command needs root. *Usage:* press `Esc` twice to toggle `sudo`
  at the front of the line.

### Modern CLI tools

- **`fzf`** — a general-purpose fuzzy finder powering interactive search. *Why:*
  one fast picker for history, files, and directories. *Usage:* `Ctrl-R`
  (history), `Ctrl-T` (insert a file path), `Alt-C` (cd into a subdir); or pipe
  anything into `fzf`.
- **`zoxide`** — a smarter `cd` that learns the directories you visit. *Why:* jump
  to a directory by a fragment of its name instead of typing the full path.
  *Usage:* `z proj` jumps to your most-used `…/project`; `zi` picks interactively.
- **`atuin`** — replaces shell history with a searchable database that also records
  exit code, duration, and directory. *Why:* a far richer, fuzzy-searchable
  history. *Usage:* press `Ctrl-R` for the full-screen history search (the Up
  arrow is left on zsh's normal per-line history).
- **`bat`** — `cat` with syntax highlighting, line numbers, and git change markers,
  themed with Afterglow to match Vim. *Why:* reading files in the terminal is much
  clearer. *Usage:* `bat file.py` (aliased to `cat`).
- **`bat-extras`** — wrappers that bring bat's highlighting to other commands:
  `batman`, `batdiff`, `prettybat`. *Why:* nicer man pages and diffs. *Usage:*
  `man ls` and `diff a b` are aliased to these.
- **`eza`** — a modern `ls` with colours, icons, a tree view, and inline git
  status. *Why:* far more readable directory listings. *Usage:* `ls`, `ll`
  (long), `la` (long + hidden), `lt`/`tree` (tree view) — all aliased to eza.
- **`fd`** — a faster, friendlier `find` with sane defaults. *Why:* simple syntax
  that skips `.gitignore`/hidden files automatically. *Usage:* `fd pattern`, or
  `fd -e py` to filter by extension.
- **`ripgrep` (`rg`)** — an extremely fast recursive grep that respects
  `.gitignore`. *Why:* search a whole tree in milliseconds. *Usage:* `rg "TODO"`,
  or `rg -t py foo` to limit to Python files.
- **`delta`** — a syntax-highlighting pager for git diffs. *Why:* readable,
  line-numbered (and side-by-side) diffs. *Usage:* configured as git's pager, so
  `git diff` and `git log -p` just look better.
- **`tmux`** — a terminal multiplexer: split panes, windows, and sessions that
  survive disconnects. *Why:* indispensable over SSH and for multitasking.
  *Usage:* prefix is `Ctrl-a`; start with `tmux`, then `Ctrl-a %` / `Ctrl-a "` to
  split. Ships with tpm + the gruvbox theme pre-loaded.
- **`vim`** — the editor, set as `$EDITOR`/`$VISUAL` with the afterglow dark
  colorscheme. *Usage:* `vim file`.
- **`git` / `curl`** — baseline tooling the rest relies on (cloning plugins,
  downloading release binaries).

### Quality-of-life extras

- **Safety aliases** — `cp`, `rm`, and `mv` run in interactive (`-i`) mode. *Why:*
  you're prompted before overwriting or deleting a file. *Usage:* automatic.
- **UbuntuMono Nerd Font** — supplies the glyphs the prompt and eza icons expect.
  *Why:* icons and prompt symbols render correctly. *Usage:* set your terminal font
  to "UbuntuMono Nerd Font Mono".

  > **WSL / SSH note:** glyphs are drawn by whatever program renders the terminal,
  > which on **WSL is the Windows terminal app** (Windows Terminal, etc.) — *not*
  > WSL. A Nerd Font installed inside the Linux filesystem (where this script puts
  > it) is invisible to it, so the icons show as boxes/tofu. Install UbuntuMono Nerd
  > Font **on Windows** (download `UbuntuMono.zip` from the
  > [nerd-fonts releases](https://github.com/ryanoasis/nerd-fonts/releases), unzip,
  > select the `.ttf` files → right-click → *Install*), then set the terminal's
  > font face to **`UbuntuMono Nerd Font Mono`** (Windows Terminal: Settings → your
  > profile → Appearance → Font face). The same applies over SSH — install and
  > select the font in your *local* terminal. tmux inherits the terminal font, so
  > there's no extra step inside tmux.

## Continuous integration

Every push and pull request runs [`.github/workflows/ci.yml`](.github/workflows/ci.yml):

- **Lint:** `shellcheck` and a `bash -n` syntax check of `install.sh`.
- **Cross-distro install:** the installer runs to completion (as root) in fresh
  Ubuntu, Debian, Fedora, Arch, and Alpine containers, then the workflow asserts
  the dotfiles were written, the core tools are on `PATH`, and the generated
  `~/.zshrc` and `starship.toml` parse.
- **Modular install:** partial installs piped like the one-liner (`--only`/`--skip`
  and `LINUXENV_ONLY`) check that exactly the selected tools and dotfiles appear,
  that dependencies are added, and that unknown component names are rejected.

## How deployment works

`install.sh` is fully **self-contained** — every dotfile is embedded in the
script itself, so a fresh box needs nothing but this one file (no repo checkout,
no extra config downloads).

`sh.pgj11.com` is simply a redirect to the raw contents of `install.sh` on
GitHub, so `curl sh.pgj11.com | bash` always fetches the latest committed
version. This repo is the source of truth; pushing a change to `install.sh` is
the deploy.
