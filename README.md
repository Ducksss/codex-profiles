<a id="readme-top"></a>

<!-- Project badges -->
[![CI][ci-shield]][ci-url]
[![macOS 13+][macos-shield]](#prerequisites)
[![MIT License][license-shield]][license-url]

<!-- Project logo -->
<div align="center">
  <a href="https://github.com/Ducksss/codex-profiles">
    <img src="https://github.com/Ducksss/codex-profiles/raw/refs/heads/main/macos/CodexProfilesMenu/Previews/app-icon.png" alt="Codex Profiles icon" width="80" height="80">
  </a>

  <h3 align="center">Codex Profiles</h3>

  <p align="center">
    Keep your personal and work ChatGPT windows open side by side on one Mac.
    <br />
    <a href="https://github.com/Ducksss/codex-profiles/blob/main/USAGE.md"><strong>Explore the docs »</strong></a>
    <br />
    <br />
    <a href="https://github.com/Ducksss/codex-profiles/blob/main/docs/launch-preview.gif">View Demo</a>
    &middot;
    <a href="https://github.com/Ducksss/codex-profiles/issues/new?template=bug_report.yml">Report Bug</a>
    &middot;
    <a href="https://github.com/Ducksss/codex-profiles/issues/new?template=feature_request.yml">Request Feature</a>
  </p>
</div>

<!-- Table of contents -->
<details>
  <summary>Table of Contents</summary>
  <ol>
    <li>
      <a href="#about-the-project">About The Project</a>
      <ul>
        <li><a href="#built-with">Built With</a></li>
      </ul>
    </li>
    <li>
      <a href="#getting-started">Getting Started</a>
      <ul>
        <li><a href="#prerequisites">Prerequisites</a></li>
        <li><a href="#installation">Installation</a></li>
      </ul>
    </li>
    <li>
      <a href="#usage">Usage</a>
      <ul>
        <li><a href="#mac-app">Mac App</a></li>
        <li><a href="#command-line">Command Line</a></li>
        <li><a href="#raycast">Raycast</a></li>
        <li><a href="#how-separation-works">How Separation Works</a></li>
      </ul>
    </li>
    <li><a href="#roadmap">Roadmap</a></li>
    <li><a href="#contributing">Contributing</a></li>
    <li><a href="#license">License</a></li>
    <li><a href="#contact">Contact</a></li>
    <li><a href="#acknowledgments">Acknowledgments</a></li>
  </ol>
</details>

## About The Project

<p align="center">
  <img src="https://github.com/Ducksss/codex-profiles/raw/refs/heads/main/docs/readme-showcase.png" width="880" alt="Personal and work Codex Desktop windows side by side, each with its own account settings open." />
  <br />
  <sub>Original Codex Desktop screenshot with private details hidden. Profiles now open in ChatGPT.</sub>
</p>

Codex Profiles lets you open a work project without signing out of your
personal account. Each named profile keeps its own Codex home and, on macOS,
its own local ChatGPT window data.

Open a project from the [Mac app](#mac-app) or use the
[command line](#command-line) on macOS or Linux. Both use the same profiles
and remember which profile you assigned to each project.

This is a community project, unaffiliated with OpenAI.

### Built With

- **Swift and AppKit** for the macOS menu bar app.
- **Bash and standard system tools** for the CLI.
- **TypeScript** for the optional Raycast extension.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Getting Started

### Prerequisites

- **Mac app** — macOS 13 or later on Apple silicon or Intel, the official
  ChatGPT desktop app and Apple’s Command Line Tools. Run
  `xcode-select --install` if you need the tools.
- **Command line** — Bash on macOS or Linux and the official Codex CLI,
  either on `PATH` or bundled with ChatGPT. The Mac app also uses Codex CLI
  for quota readings and Terminal launches.

<a id="install"></a>

### Installation

**Mac app**

```sh
brew install Ducksss/tap/codex-profile
codex-profile menu install
```

Without Homebrew, run `npx -y codex-profile@latest menu install`.
The app builds on your Mac in a few minutes. Open **Codex Profiles** from
Spotlight, then [create your profiles](#mac-app).

<details>
<summary>Local builds and upgrades</summary>

The installer builds from the release source and replaces the previous copy
of **Codex Profiles.app** in **Applications** or **~/Applications**. The app
bundles its own CLI. After upgrading the standalone CLI, run
`codex-profile menu install` again to rebuild the app.

To build from a source checkout, run these commands and drag
**Codex Profiles.app** to **Applications**.

```sh
git clone https://github.com/Ducksss/codex-profiles.git
cd codex-profiles
make menu-app
open build/macos
```

Local builds are unsigned and meant only for the Mac that built them. See the
[macOS build guide](https://github.com/Ducksss/codex-profiles/blob/main/macos/README.md#build-locally)
for DMG packaging, signing and notarisation.

</details>

**Command line**

```sh
npm install -g codex-profile
```

Install the singular package, **`codex-profile`**. It provides both
`codex-profile` and `codex-profiles` commands. The plural npm package belongs
to another project.

<details>
<summary>Homebrew, source, standalone and Nix</summary>

```sh
brew install Ducksss/tap/codex-profile
```

From a source checkout, run `make install`.

The standalone and Nix commands below are pinned to the `v1.5.0` release.

```sh
curl -fsSL https://raw.githubusercontent.com/Ducksss/codex-profiles/v1.5.0/install.sh \
  | CODEX_PROFILE_VERSION=v1.5.0 sh
```

```sh
nix run github:Ducksss/codex-profiles/v1.5.0
nix profile install github:Ducksss/codex-profiles/v1.5.0
```

Check your installation with `codex-profile doctor`.

</details>

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Usage

<a id="menu-bar-app-macos"></a>

### Mac App

Click a profile in the menu bar to open ChatGPT. ⌘-click to launch Codex in
Terminal. The rings show each profile’s remaining Codex CLI quota.

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github.com/Ducksss/codex-profiles/raw/refs/heads/main/docs/readme-menu-dark.png">
    <img src="https://github.com/Ducksss/codex-profiles/raw/refs/heads/main/docs/readme-menu-light.png" width="392" alt="Codex Profiles menu showing personal-site under personal and billing-api under work, with sample CLI quotas for each profile.">
  </picture>
</p>

<a id="open-your-first-profile"></a>
<a id="open-two-windows-side-by-side"></a>

1. Choose **New profile…** in the gear menu, or **Create profile…** if the menu is empty.
2. Create `personal` and `work`. Click each name and sign in to the account you want in that window. Both windows stay open.
3. Click **+**, choose **work**, then select your `billing-api` folder. Click the project to open it with that profile.

Reopening a profile keeps its local data. The `default` profile opens your
normal ChatGPT session.

<details>
<summary>Quota, alerts and appearance</summary>

#### Check quota before opening a profile

Each profile shows the remaining CLI quota of its tightest window beside a
ring. Low readings turn orange or red and show their reset time, and the
profile's ⋯ menu lists every window. Hover for details or press **⌘R** to
refresh.

The menu bar icon gains a badge when a profile runs low. Turn on
**Quota in menu bar** in the gear menu to see the lowest remaining
percentage beside the icon, or **Low-quota alerts** for a notification when a
profile crosses into low or critical. Both are off by default, and the app
never switches profiles for you.

Give each profile its own colour and symbol with **Appearance…** in its ⋯
menu, or `codex-profile appearance work --color teal`, so work and personal
are easy to tell apart. The shell prompt, Raycast and new launchers use the
same colour. To delete a profile you no longer need, use **Remove profile…**
in its ⋯ menu, or `codex-profile remove <profile>`.

For an unavailable reading, use **Sign in to Codex CLI…** in that profile's
actions menu, then refresh. Quota follows the profile's **CLI sign-in**.
ChatGPT can use a different account, and the app does not compare accounts.
A missing reading never prevents you from opening a profile. See the
[quota guide](https://github.com/Ducksss/codex-profiles/blob/main/macos/README.md#codex-usage-beside-each-profile)
for supported accounts and troubleshooting.

Enable **Open at Login** in the gear menu to keep the app available after you log in.

</details>

<details>
<summary>Project shortcuts and keyboard controls</summary>

#### Open a project with its profile

Click **+**, choose a profile if prompted, then select the project folder.
Pin frequent projects or search by name. Click a result or press Return to
open it. Use the row’s ⋯ menu to change the profile, locate a moved folder
or remove the shortcut. Bindings stay local and leave project files unchanged.

| Shortcut | Action |
| --- | --- |
| ↑ / ↓, then Return | Select and open a profile or project |
| ⌘Return or ⌘-click | Open in Terminal by default, or in ChatGPT if you changed **Return opens in** |
| ⌘1–9 | Open the corresponding visible row |
| ⌘K | Focus search |
| ⌘R | Refresh profiles, projects and quota |
| Escape | Clear search, then close the menu |
| ⌃⌥⌘P | Open the menu from any app, once **Keyboard shortcut** is on in the gear menu |

Opening the app again from Finder or Spotlight shows the menu. Terminal
actions may request macOS Automation permission on first use. The
[app guide](https://github.com/Ducksss/codex-profiles/blob/main/macos/README.md)
covers all controls and accessibility details.

</details>

<a id="command-line-usage"></a>

### Command Line

Run `codex-profile cli` to choose a profile. In the example below, the
`billing-api` folder is bound to `work`, so the picker highlights it.
Press Enter to launch Codex.

<p align="center">
  <img src="https://github.com/Ducksss/codex-profiles/raw/refs/heads/main/docs/readme-terminal.svg" width="500" alt="Terminal running codex-profile cli in billing-api. The picker lists personal and work, with work selected for this workspace.">
</p>

#### Quick Start

Open a terminal in your work project folder. Sign in to Codex for each
profile. Skip workspace binding for `personal`. For `work`, choose to bind a
workspace and accept the current folder.

```sh
codex-profile setup personal
codex-profile setup work
codex-profile cli
```

To skip the picker, run `codex-profile cli work`. To use the profile assigned
to the current project, run `codex-profile run`.

<details>
<summary>Open both ChatGPT windows from Terminal on macOS</summary>

With ChatGPT installed, run these commands using your own project folders.
Omit the paths to use the current folder.

```sh
codex-profile init personal
codex-profile init work
codex-profile app personal ~/Dev/personal-site
codex-profile app work ~/Dev/billing-api
```

</details>

<a id="everyday-workflows"></a>

<details>
<summary>Launch profiles and projects from the terminal</summary>

```sh
codex-profile cli work exec "review this repo"
codex-profile app work
codex-profile workspace bind . work
codex-profile run
codex-profile run --app
```

Run `codex-profile cli` without a name for the profile picker. `app work`
opens a named ChatGPT window on macOS. `run` uses the nearest project binding.

#### Command reference

Run `codex-profile help` for all commands or `codex-profile help app` for
one command. `codex-profile status` reports Codex-local status only, and
`codex-profile usage` shows each profile's remaining Codex quota.

[Full manual and FAQ](USAGE.md) · [Shell integration](USAGE.md#activate-a-codex-home-in-the-current-shell) ·
[Completions](USAGE.md#shell-completions) · [Environment overrides](USAGE.md#environment-overrides)

For agent-led setup, use [agent.md](agent.md) or the
[machine-readable guide](https://ducksss.github.io/codex-profiles/llms.txt).

#### Platform support

CLI commands work on macOS and Linux. `app`, `launcher create` and
`menu install` require macOS. Shell integration supports Bash, Zsh and Fish. `NO_COLOR=1` disables
terminal colours, and piped help is plain text.

</details>

For more examples, see the [full manual](USAGE.md),
[Mac app guide](https://github.com/Ducksss/codex-profiles/blob/main/macos/README.md)
or [30-second overview](https://github.com/Ducksss/codex-profiles/blob/main/docs/launch.mp4).

### Raycast

The optional [Raycast extension](https://github.com/Ducksss/codex-profiles/blob/main/raycast/README.md)
opens profiles and projects in ChatGPT or Terminal and shows remaining CLI
quota. To run it from a source checkout with Node.js, use
`cd raycast && npm install && npm run dev`.

### How Separation Works

| Profile | Codex home | ChatGPT window |
| --- | --- | --- |
| `default` | `~/.codex` | Your normal Desktop session |
| `work` | `~/.codex-work` | Separate local state, including `electron-user-data/` in that home |
| Any other name | `~/.codex-<name>` | Its own local state, kept when reopened |

A named window's state covers **Chat, Work and Codex**. CLI commands such as
`cli`, `login`, `env` and `use` select Codex state only and do not switch an
open ChatGPT window. Profiles do not inherit from `default`.

The tool opens the original signed ChatGPT app and does not read or copy
authentication file contents or ChatGPT cookies. Desktop launch refuses a
non-empty `CODEX_ACCESS_TOKEN` override.

**Profiles separate local state only.** They do not enforce account or
server-side boundaries. SSH keys, keychains and other OS credentials remain
shared. For stronger separation, use different OS users.
Read the [security model](SECURITY.md) and
[configuration-sharing guide](USAGE.md#share-configuration-not-identity-or-runtime-state).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Roadmap

- [x] Native menu bar app with profile, quota and project controls.
- [x] Universal app and DMG builds with signing and notarisation support.
- [x] Local installation with `codex-profile menu install`.
- [ ] Publish a signed and notarised macOS app.

See the [changelog](CHANGELOG.md) and [open issues](https://github.com/Ducksss/codex-profiles/issues).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contributing

1. Fork the repository and create a branch for your change.
2. Follow the [contributor guide](https://github.com/Ducksss/codex-profiles/blob/main/CONTRIBUTING.md) and add tests for any behavior changes.
3. Run `make check` and open a pull request describing what you tested.

The [coding-agent instructions](https://github.com/Ducksss/codex-profiles/blob/main/AGENTS.md)
cover the project layout and safety boundaries.

### Top Contributors

Thanks to [everyone who has contributed](https://github.com/Ducksss/codex-profiles/graphs/contributors)
to the app, CLI and documentation.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## License

Distributed under the [MIT License](LICENSE).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

## Contact

[GitHub Discussions](https://github.com/Ducksss/codex-profiles/discussions) ·
[Project site](https://ducksss.github.io/codex-profiles/) ·
[Source repository](https://github.com/Ducksss/codex-profiles)

For security reports, follow [SECURITY.md](SECURITY.md).

<p align="right">(<a href="#readme-top">back to top</a>)</p>

<a id="acknowledgements"></a>

## Acknowledgments

- [Best-README-Template](https://github.com/othneildrew/Best-README-Template) for the README structure.
- [Shields.io](https://shields.io/) for the project badges.

<p align="right">(<a href="#readme-top">back to top</a>)</p>

[ci-shield]: https://github.com/Ducksss/codex-profiles/actions/workflows/ci.yml/badge.svg
[ci-url]: https://github.com/Ducksss/codex-profiles/actions/workflows/ci.yml
[macos-shield]: https://img.shields.io/badge/macOS-13%2B-lightgrey.svg
[license-shield]: https://img.shields.io/badge/license-MIT-blue.svg
[license-url]: LICENSE
