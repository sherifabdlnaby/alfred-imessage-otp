# Alfred iMessage OTP

<img src="src/icon.png" width="128" alt="Alfred iMessage OTP icon">

Alfred workflow to grab OTP codes from recent iMessages and copy them to clipboard.

macOS's built-in verification code autofill doesn't work in Chrome, so this provides a quick `otp` keyword to grab codes.

<p align="center">
  <img src="preview.jpg" alt="Preview" width="700">
</p>

## Installation

1. Download the `.alfredworkflow` file from [Releases](https://github.com/sherifabdlnaby/alfred-imessage-otp/releases)
2. Double-click to install in Alfred
3. Grant **Full Disk Access** to Alfred (System Settings → Privacy & Security → Full Disk Access)

### Verifying the download

Each release bundle carries build provenance. Verify it came from this repo's pipeline before installing:

```sh
gh attestation verify alfred-imessage-otp-<version>.alfredworkflow --owner sherifabdlnaby
```

### Cutting a release

Merges to `main` are tagged automatically from the PR's bump label (`major` / `minor` / `patch`, or `skip-release`). See [CONTRIBUTING.md](.github/CONTRIBUTING.md).

## Usage

Type `otp` in Alfred to see recent verification codes from your iMessages.

- Select a code to copy it to clipboard
- Press `⌘L` on any result to see the full message text

## How it works

Reads the last 50 received messages from the past 24 hours from the iMessage database and extracts verification codes using:

1. **Keyword-anchored matching** - codes near words like "code", "OTP", "PIN", "verification", "passcode"
2. **Broad fallback** - any 4-8 digit number (filtering out years and round numbers)

## Requirements

- macOS
- [Alfred](https://www.alfredapp.com/) with Powerpack
- Full Disk Access for Alfred

## Development

This repo uses [**mise**](https://mise.jdx.dev) to pin its tools (Node, linters), expose tasks, and wire git hooks, so everyone builds with the same versions and commands. `mise.toml` is the source of truth for tools, tasks, and env.

### 1. Install mise (first time on this machine)

<details>
<summary><b>macOS / Linux</b></summary>

```sh
brew install mise          # macOS / Linux (Homebrew)
# or: apt install mise · dnf install mise · pacman -S mise · …
```

No package manager? See the [installation docs](https://mise.jdx.dev/installing-mise.html) for other install methods.

</details>

<details>
<summary><b>Activate mise in your shell (zsh / bash)</b></summary>

```sh
echo 'eval "$(mise activate zsh)"'  >> ~/.zshrc   # zsh
echo 'eval "$(mise activate bash)"' >> ~/.bashrc  # bash
```

Restart your shell afterwards. Other shells: [activation docs](https://mise.jdx.dev/getting-started.html).

</details>

Confirm your install is healthy:

```sh
mise doctor
```

In a new clone it can say that the config files are not trusted. That is normal: the setup command trusts them.

### 2. Prerequisites

`zip` is needed to package the `.alfredworkflow` archive (pre-installed on macOS; `apt install zip` on Debian/Ubuntu). `mise run setup` checks for it and prints how to fix it if missing (`mise doctor project` runs the checks alone).

### 3. Set up the project

From the repo root:

```sh
mise run setup  # install pinned tools + deps (git hooks self-install via mise)
```

### Everyday commands

| Command                                  | What it does                                                          |
| ---------------------------------------- | --------------------------------------------------------------------- |
| `mise run check` (alias `mise run lint`) | Run all linters, formatters, and validators. Add `--fix` to auto-fix. |
| `mise run test`                          | Run the fast test suite (placeholder until tests are added).          |
| `mise run build`                         | Zip `src/` into the `.alfredworkflow`.                                |
| `mise run clean`                         | Remove `build/` and `src/node_modules/`.                              |
| `mise tasks`                             | List every available task.                                            |

Run `mise run <task> --help` for a task's options.

### Git hooks

`mise run setup` runs `mise install`, which self-installs git hooks (via [hk](https://hk.jdx.dev), configured in `.config/hk.pkl`) through a postinstall step. On **commit**, your staged files are formatted and linted; a **push** runs the slower push gates and tests. CI runs the lint gates as `mise run check`, so problems surface before review. Skip them for a WIP commit with `git commit --no-verify`.

## Credits

Icon by [juicy_fish on Freepik](https://www.freepik.com/icon/passcode_9723037)
