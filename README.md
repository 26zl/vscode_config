# VS Code Setup

One safe, predictable VS Code baseline for Linux, macOS and Windows, locally
and over Remote-SSH. Untrusted folders open in restricted mode with automatic
tasks and terminals blocked; telemetry, experiments, VS Code's built-in Copilot
and Cloud Changes, the AI features bundled with GitLens, Ansible and Atlassian,
format-on-save and Git autofetch are off. Anything
that applies to a single repo belongs in that repo's `.vscode/settings.json`,
not here.

## Install

```sh
./install.sh                          # symlink + the [core] group
./install.sh --no-ext                 # symlink only
./install.sh --groups core,k8s,ops    # pick groups (or: all)
./install.sh --role sysadmin          # bundle: core,k8s,ops
./install.sh --groups all --profile Cybersec  # into an existing profile
./install.sh --copy                   # copy instead of symlink (Windows)
./install.sh --download --role sysadmin  # VSIX bundle for a machine without internet
./install.sh --offline                # install that bundle there
```

Installing extensions requires VS Code 1.125 or newer; without the `code` CLI,
the default run exits before changing anything (`--no-ext` still installs only
the settings). It symlinks `settings.json` into the user directory
(`~/.config/Code/User/` on Linux, `~/Library/Application Support/Code/User/` on
macOS, `%APPDATA%\Code\User\` on Windows), backing up an existing file as
`settings.json.backup.<date>`. Update a linked config with `git pull --autostash`
here: extensions keep writing their own keys into the file, and a plain `git pull`
stops whenever upstream changed it. To roll back, remove the installed link or
copy and rename the backup in that same user directory to `settings.json`.

Files auto-save when the editor loses focus. Local history keeps earlier
versions, but not of `.env`, key, vault, kubeconfig and Terraform variable or
state files. Format-on-save is off; turn on `editor.formatOnSave` in a project
that needs it.

**Windows**: run the scripts from Git Bash, not PowerShell. The NTFS symlink
needs Developer Mode on or an elevated shell — without it the install stops at
a preflight check before touching anything and you use `--copy`, which does not
track the repo, so rerun it after every `git pull`. Ansible stays POSIX-only:
use it inside WSL or Remote-SSH, not in a local Windows workspace.

**WSL and Remote-SSH**: the window reads local user settings, but workspace
extensions run on the remote side and are installed separately — a fresh
distro or host has none. For SSH, set `remote.SSH.defaultExtensions` to seed
every new host; they are fetched locally and pushed through the tunnel
(`remote.downloadExtensionsLocally`). For WSL, drive the server CLI:

```sh
srv=$(ls -td ~/.vscode-server/bin/*/bin/code-server | head -1)
"$srv" --install-extension redhat.ansible    # and the rest of the group
sudo apt install shellcheck shfmt
```

A host needs a writable home for `~/.vscode-server` (a few hundred MB) and a
glibc new enough for it. Editing root-owned files needs `sudoedit` — VS Code
cannot elevate on its own.

## Extension groups

`extensions.txt` is split into `[groups]`; `install.sh` installs `[core]`
unless told otherwise. Roles bundle them: `sysadmin` = core,k8s,ops ·
`cybersec` = core,k8s,ops,security · `fullstack` = core,fullstack,ops. On
Windows, or for a `--download --platform win32-*` bundle, every role and
`all` also take `windows`; elsewhere `all` leaves it out.

| Group | What |
| --- | --- |
| `core` | Ansible, YAML, Python/Ruff, ShellCheck, shfmt, containers, Terraform, systemd, Jinja2, TOML, EditorConfig, GitLens, Remote-SSH, Dev Containers, markdownlint |
| `k8s` | Kubernetes Tools, OpenShift Connector |
| `ops` | Log highlighting, Rainbow CSV, Error Lens |
| `security` | Hex editor, LLDB, C/C++, PowerShell, Snyk |
| `fullstack` | ESLint, Prettier, Tailwind, Vue, Svelte, Playwright, PostgreSQL, Redis, GitHub PRs and Actions, Bitbucket and Jira, Live Server |
| `windows` | Remote-WSL (Windows-only, so it is not in `core`; roles add it on Windows) |
| `ai` | Claude Code, Continue (local Ollama model) |
| `extras` | Spell checker, icon theme |

Add an id under a group, or open a new one with a `[name]` header — then add
the id, and any extension it depends on, to `extensions.allowed` in
`settings.json` and `AllowedExtensions` in `policy.json`, or VS Code refuses the
install. `test.sh` fails when an id is missing or the two lists differ, so the
mistake surfaces early.

Unlisted extensions and pre-releases are blocked, and updates wait until a
release is 72 hours old, except for VS Code's trusted publishers. Marketplace
signatures are verified. The delay covers updates only: a fresh install takes
the newest release, so check its Marketplace date first or pin it as
`publisher.name@1.2.3` in `extensions.txt`, which also marks closed-source and
unmaintained entries. Cloud services need approval on a managed machine:
`security` sends code to Snyk, `ai` to Anthropic — Continue is the
local-only alternative. No role includes `ai`.

For a role-specific extension set, use VS Code **Profiles** (gear icon →
Profiles → New Profile) with *Settings* left shared so this baseline still
applies, then `./install.sh --profile <name>` to fill it. The extension CLI only
accepts an existing profile, and the installer checks it before changing the
settings file.

Every extension adds its own activity bar icon, and which ones show is UI state
in `state.vscdb`, not a setting. With VS Code closed, `./clean-activitybar.sh`
unpins all but Explorer, Search, Source Control, Extensions, Remote Explorer,
Kubernetes and Containers, in the panel all but Problems, Output, Terminal and
Ports, and hides the Accounts menu, the sign-in and Settings Sync entry point;
`--dry-run` lists the changes first, and a run backs the database up next to
itself. Edit the lists at the top of its Python program to keep more;
right-click the bar in VS Code to bring one back for the day. It applies to
the default profile only, and on Windows it runs from Git Bash, not inside
WSL, where VS Code keeps no UI state.

## External tools

```sh
sudo dnf install ShellCheck shfmt      # Fedora/RHEL
sudo apt install shellcheck shfmt      # Debian/Ubuntu
brew install shellcheck shfmt          # macOS
winget install koalaman.shellcheck     # Windows
winget install mvdan.shfmt
```

`k8s` and `security` also expect `kubectl`, `oc` and `pwsh`; on Linux the
Kubernetes extension runs `/usr/bin/kubectl` and `/usr/bin/helm`. The font is
[MesloLGLDZ Nerd Font](https://www.nerdfonts.com/font-downloads).

`ansible-lint` lives in the project's `.venv`: choose that interpreter with
*Ansible: Select Python Environment* if the Python extension has not already.
The editor runs the Ruff bundled with its extension, and terminals do not
activate `.venv` on their own. `bootstrap.sh` creates it — run it in the
project, not in this repo. For a new Ansible or Terraform project use
[project-scaffolds](https://github.com/26zl/project-scaffolds) instead: it lays
out the whole project with hash-locked dependencies, verified collections and
CI, and its generated `.vscode/` files match this configuration.

```sh
cd ~/projects/some-playbooks
/path/to/vscode_config/bootstrap.sh ansible   # or: python | all
```

It fills `.venv` (`uv` when available) with ansible, ansible-lint, yamllint,
ruff, ansible-navigator and ansible-creator — `python` gives ruff and pytest
instead, `all` both — installs `requirements.txt` and any `requirements.yml`
collections, and reports which system binaries are still missing. On a managed
machine point `pip` and `uv` at the internal mirror with `PIP_INDEX_URL` and
`UV_DEFAULT_INDEX`. The named toolset is not version-pinned; use a project
lockfile or the scaffold above for a reproducible shared environment.

## Offline machines

Build the bundle on a machine with internet and Python 3. It lands in
`vsix/<platform>/`, which Git ignores, and each successful run replaces that
platform's bundle (a failed one leaves the previous bundle untouched):

```sh
./install.sh --download --role sysadmin      # this machine's OS and VS Code
./install.sh --download --platform win32-x64 --code-version 1.130.0
```

It takes the same groups and roles and adds every dependency. For each
extension it picks the newest release that fits the target VS Code, is not a
pre-release and is at least 5 days old; a pinned `@version` is taken as is.
Each package must match the Marketplace SHA-256 (a release without one is refused) and signature, and asset links must be https. Copy this folder,
`vsix/` included, to the offline machine, install VS Code of at least that
version there, then run:

```sh
./install.sh --offline
```

VSIX installs skip VS Code's own signature check, so `--offline` first verifies
every package with the `vsce-sign` binary shipped inside VS Code (set
`VSCE_SIGN` if it is not found). A failure stops it before anything changes;
otherwise it links the settings and installs the whole bundle without contacting
the Marketplace. Update checks fail quietly offline. JSON and YAML schema
downloads are off; `"evenBetterToml.schema.enabled": false` stops the TOML ones
too.

For the project `.venv`, download wheels on a machine with the same OS and
Python version (add `pytest` for `python` or `all`, and `-r requirements.txt`
if the project has one), then point pip and uv at them:

```sh
python3 -m pip download --dest /media/usb/wheels ansible ansible-lint yamllint ruff ansible-navigator ansible-creator
PIP_NO_INDEX=1 PIP_FIND_LINKS=/media/usb/wheels UV_OFFLINE=1 UV_FIND_LINKS=/media/usb/wheels \
  /path/to/vscode_config/bootstrap.sh ansible
```

Collections in a `requirements.yml` still need Galaxy or a local mirror.

## Maintenance

```sh
./test.sh
git add -A && git commit
```

Extensions rewrite the linked `settings.json` at any moment. `install.sh` sets
a Git clean filter in this clone that drops their machine-specific keys whenever
the file is staged, so `git status` can list it as modified while `git add`
stages nothing; `./clean-settings.sh` strips the same keys from the file itself.
`test.sh` and CI reject those keys in the index and home paths anywhere; the
path check runs last, since an extension may rewrite the file in the meantime.
`settings.json` carries no comments; say why a setting changed in the commit
message. `test.sh`, `clean-settings.sh` and `clean-activitybar.sh` need a
Python 3 (`python3`, `python`, then `py -3`).

CI runs the self-check on Ubuntu, macOS and Windows, scans history with
gitleaks, lints the workflow with actionlint and checks shell formatting with
shfmt. Dependabot updates the checkout SHA; the gitleaks, actionlint and shfmt
versions and checksums in `ci.yml` must be updated together from their
official release assets. shfmt ships no checksum file; use the SHA-256 digest
GitHub lists for the asset.

Keep Settings Sync **off** (`code --sync off`): the symlink already
distributes the file, Sync would push machine-bound extension state such as
Snyk's CLI path to every machine, and it skips the machine-scoped Ansible and
`python-envs.*` keys. `settingsSync.ignoredSettings` and
`settingsSync.ignoredExtensions` guard anyone who turns it on anyway. No
setting or policy removes Sync or sign-in from VS Code; `clean-activitybar.sh`
hides their Accounts menu, and `chat.disableAIFeatures` with the Cloud Changes
keys in `settings.json` remove the built-in Copilot and its sign-in prompts.

Extension updates install automatically once a release is 72 hours old. The
manual Update button bypasses that — check the "Last updated" date first.

## Managed machines

Users can change every value in `settings.json`, and a repo's
`.vscode/settings.json` can override many of them; neither can change a VS Code
policy. `policy.json` locks 15 of the settings on Linux, among them the
allow-list, update delay, telemetry, MCP servers and agent mode:

```sh
sudo install -D -m 644 -o root -g root policy.json /etc/vscode/policy.json
```

Restart VS Code and run *Developer: Policy Diagnostics* to see that the locks
are active. The policy allows the same extensions as `settings.json`, so it fits
every group and role; remove the ids a machine should not have from the installed
copy, such as Snyk and the `ai` group where cloud services are not approved. VS
Code ignores the whole file on a syntax error, so `test.sh` parses it and
compares it with `settings.json`.
Windows takes the same policies from the registry (`policies/VSCode.admx` in the
install directory, key `Software\Policies\Microsoft\VSCode`), macOS from a
configuration profile.

## Files

| File | What |
| --- | --- |
| `settings.json` | User settings, grouped by topic |
| `policy.json` | Locks 15 of the settings on a managed Linux machine |
| `extensions.txt` | Extensions, split into selectable `[groups]` |
| `install.sh` | Symlinks the config and installs extensions, online or from a VSIX bundle |
| `download-vsix.sh` | Fetches signed VSIX packages and dependencies for `install.sh --download` |
| `test.sh` | Self-check: settings, policy, groups, installer, offline bundle, allow-list, machine paths |
| `clean-settings.sh` | Strips machine-specific keys extensions write into `settings.json` |
| `clean-activitybar.sh` | Hides the activity bar icons and panel tabs a sysadmin does not need |
| `bootstrap.sh` | Creates a project `.venv` and reports missing system tools |
| `find-python.sh` | Python 3 lookup for the scripts that need one |

Keybindings, color theme and snippets are deliberately left out — personal, or
already shipped by the extensions. MIT licensed.
