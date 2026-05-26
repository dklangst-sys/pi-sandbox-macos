# pi-sandbox-macos

> Per-project isolated environments for the [PI coding agent](https://github.com/earendil-works/pi-mono) on macOS — powered by direnv.

---

## The problem

When you install PI globally and start using it across multiple projects, everything shares the same state:

- Extensions installed with `pi install` appear in every project
- `pi update` upgrades the binary for everyone at once
- Sessions, history, and credentials all live in one place (`~/.pi/agent/`)
- One project's configuration bleeds into another

If you want a clean, project-specific PI environment — a specific set of extensions, a pinned binary version, separate credentials, or just a blank slate for a new engagement — there is no built-in mechanism for that.

## What this delivers

A lightweight sandboxing system built on **direnv** that gives each project:

| What | Where |
|---|---|
| Its own `pi` binary | `~/.pi-workspaces/<project>/npm/bin/pi` |
| Its own `settings.json` | `~/.pi-workspaces/<project>/agent/settings.json` |
| Its own credentials | `~/.pi-workspaces/<project>/agent/auth.json` |
| Its own extensions | `~/.pi-workspaces/<project>/agent/npm/` |
| Its own session history | `~/.pi-workspaces/<project>/agent/sessions/` |

The sandbox activates automatically when you `cd` into the project folder. `pi install`, `pi update`, and `pi login` all stay within that project's workspace. Your global PI installation is never touched.

## How it works (30-second version)

Two shell functions — `mkpisbx` and `rmpisbx` — go in your `~/.zshrc`. When you run `mkpisbx MyProject`, it:

1. Creates `~/pi-sandboxes/MyProject/` as your working directory
2. Creates `~/.pi-workspaces/myproject/` as the isolated state store
3. Writes a `.envrc` that sets `PI_CODING_AGENT_DIR` and `NPM_CONFIG_PREFIX` to sandbox-local paths
4. Installs a fresh PI binary into the sandbox npm prefix
5. Copies your global `auth.json` so credentials are ready immediately

From that point on, `cd ~/pi-sandboxes/MyProject && direnv allow && pi` is all it takes.

## Who this is for

- Developers running PI across multiple client projects who need clean separation
- Anyone wanting to pin a specific PI version per project
- Teams onboarding to PI who want a reproducible, shareable setup
- Anyone who has accidentally broken their global PI environment by installing the wrong extension

> **AI-assisted setup:** This guide is structured so you can paste it directly into any AI coding assistant and ask it to set up the sandboxing environment for you. The complete shell code is included verbatim — no steps require manual inference.

---

## PI Sandbox Setup Guide for macOS

A step-by-step guide to running multiple fully isolated PI coding agent environments on a single Mac. Each sandbox gets its own PI binary, agent configuration, extensions, sessions, and credentials — completely independent from your global PI install and from every other sandbox.

---

## Prerequisites

- **macOS** (Apple Silicon or Intel)
- **Node.js 20+** and **npm** installed (verify: `node -v && npm -v`)
- **PI installed globally** — you should already be able to run `pi` in your terminal
- **Homebrew** installed (`brew --version`)

---

## How the Sandboxing Works

PI reads its configuration from a directory it calls the "agent dir." By default this is `~/.pi/agent/`. The environment variable `PI_CODING_AGENT_DIR` tells PI to use a different directory instead.

The sandbox approach uses **direnv** to automatically set three key variables whenever you `cd` into a project folder:

| Variable | Default (global) | Sandbox value |
|---|---|---|
| `PI_CODING_AGENT_DIR` | `~/.pi/agent/` | `~/.pi-workspaces/<slug>/agent/` |
| `NPM_CONFIG_PREFIX` | `~/.npm-global/` (or similar) | `~/.pi-workspaces/<slug>/npm/` |
| `TMPDIR` | system default | `~/.pi-workspaces/<slug>/tmp/` |

`PI_CODING_AGENT_DIR` controls where PI reads `settings.json`, `auth.json`, loads extensions, and writes sessions. `NPM_CONFIG_PREFIX` is where the sandbox's own `pi` binary is installed — so `which pi` resolves to the sandbox binary, not the global one. Both `pi install` and `pi update` then stay entirely within the sandbox.

### Directory layout

```
~/pi-sandboxes/
  MyProject/              ← your working directory (cd here to activate sandbox)
    .envrc                ← sets the env vars; activated by direnv
    .gitignore
    .pi/
      AGENTS.md           ← per-project PI instructions
    README.md

~/.pi-workspaces/
  myproject/              ← slug-form of the project name
    agent/
      settings.json       ← sandbox PI config (provider, model, no global extensions)
      auth.json           ← copied from global on creation; edit per-project if needed
      extensions/         ← extensions installed via `pi install` land here
      sessions/           ← PI conversation history for this sandbox
    npm/
      bin/
        pi                ← this sandbox's PI binary (symlink)
      lib/
        node_modules/
          @earendil-works/pi-coding-agent/   ← binary package
    tmp/                  ← isolated temp files
```

> **Why PI_PACKAGE_DIR is NOT used:** PI's source uses `PI_PACKAGE_DIR` as an override for its own *installation* directory (where it finds its own `package.json`, themes, etc.) — it is not a project package store. Setting it to an empty directory causes PI to crash at startup with an ENOENT error. Leave it unset.

---

## Step 1: Install direnv

direnv watches `.envrc` files and automatically loads/unloads environment variables as you `cd` into and out of directories.

```bash
brew install direnv
```

Verify:

```bash
direnv --version   # should print 2.x.x or higher
```

---

## Step 2: Add the functions to `~/.zshrc`

Open `~/.zshrc` in your editor and add the following block. Place it anywhere after your PATH setup, before the end of the file.

```bash
################ PI SANDBOXING ##################
# Functions to create and remove sandboxed PI projects
# with independent pi binary, agent config, and npm structures.
#################################################

mkpisbx() {
  local raw_name="$1"

  if [[ -z "$raw_name" ]]; then
    echo "usage: mkpisbx <project-name>"
    echo "example: mkpisbx MyProject"
    return 1
  fi

  local slug
  slug=$(echo "$raw_name" \
    | tr '[:upper:]' '[:lower:]' \
    | sed -E 's/[^a-z0-9]+/-/g; s/^-+//; s/-+$//')

  if [[ -z "$slug" ]]; then
    echo "error: could not derive a valid folder name from '$raw_name'"
    return 1
  fi

  local workspace_root="$HOME/.pi-workspaces/$slug"
  local project_root="$HOME/pi-sandboxes/$raw_name"

  mkdir -p \
    "$workspace_root/agent/extensions" \
    "$workspace_root/npm/bin" \
    "$workspace_root/npm/lib" \
    "$workspace_root/tmp" \
    "$project_root/.pi"

  cat > "$project_root/.envrc" <<EOF
export PI_WORKSPACE_ROOT="\$HOME/.pi-workspaces/$slug"

export PI_CODING_AGENT_DIR="\$PI_WORKSPACE_ROOT/agent"
export NPM_CONFIG_PREFIX="\$PI_WORKSPACE_ROOT/npm"
export PI_TMPDIR="\$PI_WORKSPACE_ROOT/tmp"

export PATH="\$NPM_CONFIG_PREFIX/bin:\$PATH"
export TMPDIR="\$PI_TMPDIR"

mkdir -p \\
  "\$PI_CODING_AGENT_DIR/extensions" \\
  "\$NPM_CONFIG_PREFIX/bin" \\
  "\$NPM_CONFIG_PREFIX/lib" \\
  "\$PI_TMPDIR"
EOF

  cat > "$workspace_root/agent/settings.json" <<EOF
{
  "lastChangelogVersion": "0.73.1",
  "defaultProvider": "minimax",
  "defaultModel": "MiniMax-M2.7-highspeed",
  "defaultThinkingLevel": "high",
  "extensions": [
    "~/.pi-workspaces/$slug/agent/extensions"
  ],
  "packages": [],
  "theme": "dark"
}
EOF

  cat > "$project_root/.pi/AGENTS.md" <<EOF
# $raw_name

Project-local instructions for Pi.

## Environment
- This project uses a direnv-managed Pi sandbox.
- Keep installs, packages, and config local to this project workspace.
- Do not assume tools or configuration from other Pi sandbox projects.

## Working style
- Prefer project-local context and repository files first.
- Keep changes minimal and explicit.
- Ask before making broad refactors.
EOF

  cat > "$project_root/README.md" <<EOF
# $raw_name

This project was scaffolded with the mkpisbx helper.

## Pi sandbox
This folder uses direnv for a project-specific Pi and npm environment.

### Workspace state
- Pi config/state: ~/.pi-workspaces/$slug/agent
- npm prefix for this project: ~/.pi-workspaces/$slug/npm

## First steps
1. cd "$project_root"
2. direnv allow
3. pi

## Notes
- Running pi from this folder uses this project's isolated Pi binary and agent config.
- npm global installs from this folder go into this project's sandbox prefix.
EOF

  cat > "$project_root/.gitignore" <<'EOF'
node_modules/
.env
.DS_Store
EOF

  echo "Installing pi binary into sandbox npm prefix..."
  NPM_CONFIG_PREFIX="$workspace_root/npm" npm install -g @earendil-works/pi-coding-agent

  if [[ -f "$HOME/.pi/agent/auth.json" ]]; then
    cp "$HOME/.pi/agent/auth.json" "$workspace_root/agent/auth.json"
    echo "Copied auth credentials from global PI installation."
  fi

  echo ""
  echo "Created Pi sandbox project:"
  echo "  Project:   $project_root"
  echo "  Workspace: $workspace_root"
  echo ""
  echo "Next steps:"
  echo "  cd \"$project_root\""
  echo "  direnv allow"
  echo "  pi"
}

rmpisbx() {
  local raw_name="$1"

  if [[ -z "$raw_name" ]]; then
    echo "usage: rmpisbx <project-name>"
    echo "example: rmpisbx MyProject"
    return 1
  fi

  local slug
  slug=$(echo "$raw_name" \
    | tr '[:upper:]' '[:lower:]' \
    | sed -E 's/[^a-z0-9]+/-/g; s/^-+//; s/-+$//')

  local workspace_root="$HOME/.pi-workspaces/$slug"
  local project_root="$HOME/pi-sandboxes/$raw_name"

  if [[ ! -d "$project_root" && ! -d "$workspace_root" ]]; then
    echo "error: no sandbox found for '$raw_name'"
    echo "  checked: $project_root"
    echo "  checked: $workspace_root"
    return 1
  fi

  echo "Removing Pi sandbox:"
  [[ -d "$project_root" ]]  && echo "  Project:   $project_root"
  [[ -d "$workspace_root" ]] && echo "  Workspace: $workspace_root"
  echo ""
  read "confirm?Confirm removal? [y/N] "
  if [[ "$confirm" != "y" && "$confirm" != "Y" ]]; then
    echo "Aborted."
    return 0
  fi

  [[ -d "$project_root" ]]  && rm -rf "$project_root"
  [[ -d "$workspace_root" ]] && rm -rf "$workspace_root"
  echo "Done."
}

eval "$(direnv hook zsh)"

################ END PI SANDBOXING ##################
```

> **Important:** The `eval "$(direnv hook zsh)"` line must appear in your `.zshrc`. If you already have it elsewhere in the file, do not add it again — just add the two functions.

---

## Step 3: Reload your shell

```bash
source ~/.zshrc
```

---

## Step 4: Create your first sandbox

```bash
mkpisbx MyProject
```

This will:
1. Create `~/pi-sandboxes/MyProject/` with `.envrc`, `.gitignore`, `.pi/AGENTS.md`, and `README.md`
2. Create `~/.pi-workspaces/myproject/` with the agent config, npm prefix, and tmp directories
3. Write a `settings.json` in the sandbox agent dir (no extensions, your preferred provider/model)
4. Install the PI binary (`@earendil-works/pi-coding-agent`) into the sandbox npm prefix (~10–15 seconds)
5. Copy `~/.pi/agent/auth.json` into the sandbox if it exists (so you don't need to re-login)

---

## Step 5: Activate and run

```bash
cd ~/pi-sandboxes/MyProject
direnv allow          # one-time approval; re-run after any .envrc edit
which pi              # should print ~/.pi-workspaces/myproject/npm/bin/pi
pi                    # launch PI — TUI opens using sandbox config
```

> **Note:** `direnv allow` must be re-run any time `.envrc` is edited. This is direnv's built-in safety mechanism — it re-prompts whenever a file it controls changes.

---

## Step 6: Set up credentials (if auth was not copied)

If `~/.pi/agent/auth.json` did not exist at sandbox creation time, you will need to authenticate:

```bash
# from inside the sandbox directory (direnv must be active)
pi login
```

This writes credentials to `~/.pi-workspaces/<slug>/agent/auth.json` — **only** inside this sandbox. Other sandboxes are unaffected.

To change credentials for one sandbox without touching others:

```bash
rm ~/.pi-workspaces/myproject/agent/auth.json
pi login
```

---

## Daily Usage

### Start working

```bash
cd ~/pi-sandboxes/MyProject   # direnv activates automatically
pi                            # opens the TUI
```

### Install an extension into a sandbox

```bash
cd ~/pi-sandboxes/MyProject
pi install npm:pi-web-access
```

Extensions install to `~/.pi-workspaces/myproject/agent/npm/node_modules/`. They do not appear in any other sandbox or in the global PI environment.

### Update the sandbox PI binary

```bash
cd ~/pi-sandboxes/MyProject
pi update              # updates binary + any installed extensions
pi update --self       # binary only
pi update --extensions # extensions only
```

Both commands detect the sandbox npm prefix from the binary's own path and stay entirely within `~/.pi-workspaces/myproject/npm/`. The global `~/.npm-global/` installation is never touched.

### List installed extensions

```bash
pi list
```

### Remove a sandbox

```bash
rmpisbx MyProject
```

Prompts for confirmation, then removes both `~/pi-sandboxes/MyProject/` and `~/.pi-workspaces/myproject/`.

---

## Customising `settings.json`

The sandbox `settings.json` is written to `~/.pi-workspaces/<slug>/agent/settings.json` at creation time. Edit it directly to change provider, model, or thinking level.

**Common providers and models:**

```json
// MiniMax (default in this setup)
"defaultProvider": "minimax",
"defaultModel": "MiniMax-M2.7-highspeed",
"defaultThinkingLevel": "high"

// Anthropic Claude
"defaultProvider": "anthropic",
"defaultModel": "claude-opus-4-7",
"defaultThinkingLevel": "none"

// OpenAI
"defaultProvider": "openai",
"defaultModel": "o3",
"defaultThinkingLevel": "none"
```

The `packages` array controls which extensions PI auto-installs on startup. Leave it as `[]` for a clean environment and use `pi install` to add extensions explicitly.

The `extensions` array is the path PI scans for loaded extensions. Leave it pointing at the sandbox extensions dir — this is what keeps extensions isolated between projects.

---

## How Isolation is Enforced

| Operation | Where it writes | Why it's isolated |
|---|---|---|
| `pi` (launch) | reads `PI_CODING_AGENT_DIR/settings.json` | `PI_CODING_AGENT_DIR` points to sandbox |
| `pi login` | writes `PI_CODING_AGENT_DIR/auth.json` | same |
| sessions / history | `PI_CODING_AGENT_DIR/sessions/` | same |
| `pi install npm:foo` | `PI_CODING_AGENT_DIR/npm/node_modules/foo` | extension install root derived from agent dir |
| `pi update --self` | `NPM_CONFIG_PREFIX/` (via inferred `--prefix`) | binary path resolves to sandbox npm prefix |
| `npm install -g` (manual) | `NPM_CONFIG_PREFIX/lib/node_modules/` | direnv sets `NPM_CONFIG_PREFIX` to sandbox |

---

## Troubleshooting

### PI crashes with `ENOENT: no such file or directory, open '.../packages/package.json'`

Your `.envrc` has `PI_PACKAGE_DIR` set. Remove that line — `PI_PACKAGE_DIR` is an internal PI override for its own installation path, not a project package dir. Setting it to an empty directory causes PI to crash immediately at startup. Re-run `direnv allow` after editing `.envrc`.

### `which pi` shows the global binary, not the sandbox one

direnv is not active. Either:
- You haven't run `direnv allow` yet in this sandbox
- You edited `.envrc` and need to re-run `direnv allow`
- The `eval "$(direnv hook zsh)"` line is missing from your `.zshrc`

### PI is loading the wrong settings / using global extensions

Same root cause as above — `PI_CODING_AGENT_DIR` is not set, so PI falls back to `~/.pi/agent/`. Confirm with:

```bash
echo $PI_CODING_AGENT_DIR   # should print ~/.pi-workspaces/<slug>/agent
```

If empty, run `direnv allow`.

### `direnv allow` says `.envrc is blocked` after I edited it

This is expected and intentional — direnv re-blocks `.envrc` whenever the file changes as a security measure. Just run `direnv allow` again.

### `mkpisbx` installs an older version of the PI binary

The PI binary has already been renamed once — from `@mariozechner/pi-coding-agent` to `@earendil-works/pi-coding-agent` — and may move again as the project evolves. The function currently installs `@earendil-works/pi-coding-agent`. If npm prints a deprecation warning like `please use @new-scope/pi-coding-agent instead`, that is your signal to update two places in `mkpisbx` in `~/.zshrc`:

1. The `npm install -g` line near the bottom of the function
2. The `lastChangelogVersion` in the `settings.json` heredoc (optional — PI updates this on first run anyway)

You can also run `pi update --self` inside any existing sandbox to migrate that sandbox's binary to the new package name without recreating it.

---

## Reference: File Locations

| Path | Purpose |
|---|---|
| `~/pi-sandboxes/<Name>/` | Project working directory |
| `~/pi-sandboxes/<Name>/.envrc` | direnv env var declarations |
| `~/pi-sandboxes/<Name>/.pi/AGENTS.md` | Per-project PI instructions |
| `~/.pi-workspaces/<slug>/agent/settings.json` | Sandbox PI config |
| `~/.pi-workspaces/<slug>/agent/auth.json` | Sandbox API credentials |
| `~/.pi-workspaces/<slug>/agent/extensions/` | Manually placed extensions |
| `~/.pi-workspaces/<slug>/agent/npm/` | Extensions installed via `pi install` |
| `~/.pi-workspaces/<slug>/agent/sessions/` | Conversation history |
| `~/.pi-workspaces/<slug>/npm/bin/pi` | Sandbox PI binary (symlink) |
| `~/.pi-workspaces/<slug>/npm/lib/node_modules/` | Sandbox npm global packages |
| `~/.pi-workspaces/<slug>/tmp/` | Sandbox temp files |
