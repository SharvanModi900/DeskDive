# Contributing to DeskDive

DeskDive is built around a small core (~17 MB single native binary) and fast iteration. Because the primary maintainer's workstation runs Linux X11, community contributions across macOS, Windows, Wayland compositors, and local model setups are essential. See [`GOVERNANCE.md`](GOVERNANCE.md) for priority platform areas and the path to becoming a Triage Collaborator or Platform Maintainer.

DeskDive follows an **open intake, strict merge bar** workflow: opening a PR is lightweight, while safety, licensing, binary-size, and verification standards before merge remain strict.

## Before opening a pull request

### Direct PRs welcome

You do not need prior issue approval before opening a PR for:

- Bug fixes with clear reproduction steps and verification
- macOS, Windows, or Linux Wayland (Hyprland, KDE Plasma, GNOME) platform fixes and backend support
- Model adapters, routing improvements, and tests
- Accurate documentation updates and typo fixes

### Discuss first (recommended for major changes)

For changes that modify core traits ([`DesktopBackend`](src/desktop/mod.rs), [`Overlay`](src/overlay/mod.rs), [`AudioBackend`](src/audio/mod.rs), [`Brain` / `Motor` / `Verify`](src/models/mod.rs)), add dependencies that meaningfully grow the ~17 MB release binary, touch safety gates (physical takeover or `Confirm`), or introduce a large new feature, open a short Issue or [Discussion](https://github.com/lymvista/DeskDive/discussions) first so we can align on scope and avoid rework.

### Out-of-scope PRs

Unsolicited badge-only edits, drive-by repo-wide formatting sweeps, speculative refactors, or untested PRs may be closed without review.

### Questions and setup help

Use [GitHub Discussions](https://github.com/lymvista/DeskDive/discussions) for installation questions, routing configs, and local model setups instead of opening an issue.

Community expectations are in the [Code of Conduct](CODE_OF_CONDUCT.md).

## Your first pull request

DeskDive uses the standard GitHub fork-and-pull-request workflow: you push changes to
your own copy of the repository, then request a merge into `main`. The repository has no
write access for contributors, so this is the only path to a merged change.

**Work one issue at a time.** One branch, one issue, one pull request. `.github/workflows/pr-gate.yml`
labels every open PR by diff size (`size/XS` under 30 changed lines, `size/S` under 120, `size/M`
under 400, `size/L` above), and a focused diff is faster to review and merge than a bundled one.

### 1. Fork, then clone your fork

Fork <https://github.com/lymvista/DeskDive> with the **Fork** button, then clone **your** fork
rather than the upstream repository. Cloning upstream leaves you with nowhere to push.

```sh
git clone https://github.com/<your-username>/DeskDive.git
cd DeskDive
git remote -v   # origin should point at your fork
```

### 2. Track the upstream repository

Add the canonical repository as a second remote so you can pull official changes:

```sh
git remote add upstream https://github.com/lymvista/DeskDive.git
git fetch upstream
```

Always fetch from `upstream`, and never push to it.

### 3. Start each change from a fresh branch

Branch from an up-to-date `main`, and name the branch after the issue you are addressing:

```sh
git switch -c fix-123-hud-scale upstream/main
```

If `main` moves while your branch is open, rebase instead of merging so the PR stays a
clean set of commits:

```sh
git fetch upstream
git rebase upstream/main
```

### 4. Verify before pushing

Run the checks in [Verification](#verification) for your platform. Add or adjust tests for
behavior changes, and note anything you could not test on your machine.

### 5. Push and open the pull request

```sh
git push -u origin fix-123-hud-scale
```

GitHub prints a comparison link. Confirm the base is `lymvista/DeskDive` branch `main` and the
compare head is your fork's branch, then fill in [`.github/PULL_REQUEST_TEMPLATE.md`](.github/PULL_REQUEST_TEMPLATE.md) —
the **Verification** and **AI Assistance** fields are the ones most likely to block a review.

### Resyncing before the next issue

Once a PR is merged (or before you start unrelated work), refresh your `main`:

```sh
git switch main
git pull upstream main --ff-only
git push origin main
```

Then create a new branch as in step 3. Reusing an already-merged branch for a second issue
re-opens the closed PR's diff and is the most common way to accidentally bundle two concerns.

> **On Windows:** every command above is identical in PowerShell. Use `scripts/install.ps1` where
> the docs reference `scripts/install.sh`, and run `sh -n scripts/install.sh` from Git Bash or WSL.

## AI-assisted contributions

**AI-assisted and AI-written code is welcome.** DeskDive evaluates contributions by correctness, scope, and verification, not by which editor or model helped write the patch.

Every PR using AI tools must meet the same standards:

1. Keep the change focused on a single concern (and discuss core trait, safety-gate, or major dependency changes early).
2. Actually test the modified behavior (automated checks plus real hardware or concrete reproduction where applicable).
3. Briefly note the tool/model used and what was tested in the PR template (checking whether a human also read the diff line by line is optional, and simply helps reviewers know where to focus).

Untested PRs (whether written by a human or AI), or diffs padded with unrelated defensive refactors, may be closed without review.

## Review cadence and community testing

- DeskDive reviews and merges PRs on a regular cadence aligned with the active release milestone, prioritizing focused bug fixes and real-hardware platform fixes.
- Real-machine testing on open PRs (especially macOS, Wayland compositors, and multi-monitor Windows) is welcome in PR comments and directly helps unblock merges.
- PRs with missing verification, failing CI, or merge conflicts may be labeled `needs-info` until updated (auto-closed after **30 days** of inactivity, and always reopenable).
- Valid work targeting an upcoming milestone may be labeled `deferred` while the current milestone settles.

## Architecture

- Implement desktop, HUD, and audio changes behind [`DesktopBackend`](src/desktop/mod.rs),
  [`Overlay`](src/overlay/mod.rs), and [`AudioBackend`](src/audio/mod.rs).
  Keep model adapters behind [`Brain`, `Motor`, and `Verify`](src/models/mod.rs).
- Keep platform code in target-specific modules. Gate Wayland and compositor
  support behind `--features wayland`. Report unsupported capabilities in
  `Capabilities` and `deskdive doctor`.
- Keep the default release build near 17 MB as a single binary. Record the
  release-size impact of new dependencies in the PR.

## Safety and protocols

- Physical mouse or keyboard input must let the user take over immediately.
  HUD `Stop` and double-Escape must release held inputs. Leave `input_injection`
  unavailable on backends that cannot demonstrate both guarantees.
- Destructive actions require a physical click on `Confirm` in the local HUD.
  MCP requests, model output, and synthetic input must never bypass this gate.
- Exclude the HUD from screenshots and restore it after capture, including on
  error or cancellation.
- `deskdive mcp` owns stdin and stdout. Write only newline-delimited JSON-RPC
  to stdout, send diagnostics to stderr, and never prompt on a TTY.
- External command backends are opt-in through validated local TOML. Pass
  arguments as argv arrays and forbid `sh -c` interpolation. Bound execution
  time, reap child processes, and use environment variable names for credentials.

## Verification

Use Rust 1.89 or newer. Run these checks for your platform before submitting:

```sh
cargo fmt --all --check
cargo clippy --locked --all-targets -- -D warnings
cargo test --locked
sh -n scripts/install.sh
```

On Linux, use Xvfb for the tests and check the Wayland feature build as well:

```sh
cargo clippy --locked --all-targets --features wayland -- -D warnings
xvfb-run -a cargo test --locked
xvfb-run -a cargo test --locked --features wayland
```

Report the OS, hardware or compositor, and observed before/after results for real desktop testing. Include exact commands and results for automated tests, builds, and lints, and state clearly what remains unverified. Never commit API keys, model weights, virtual environments, or private screen recordings.

## Licensing

Contributions are licensed under `MIT OR Apache-2.0`. Keep direct and transitive
dependencies compatible with both licenses and exclude GPL and AGPL dependencies.
The core binary must run without Python or Node.js.
