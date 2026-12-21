# AGENTS.md

## Toolchain (mise)

This project uses [**mise**](https://mise.jdx.dev) to pin tools, run tasks, and install git hooks. `mise.toml` is the source of truth. Do not install tools by hand or add ad-hoc scripts; add a mise tool or task instead.

**Setup** (once, and per new worktree): `mise run setup`.

**Run via mise.** Git hooks run `mise run check` and tests; run them by hand outside the hooks, and run `mise run check` before calling work done. Examples:

```sh
mise run check                 # all linters/formatters/validators (alias: lint); add --fix to auto-fix
mise run test                  # fast tests (placeholder, none yet)
mise run build                 # zip src/ into the .alfredworkflow (--version stamps info.plist)
mise tasks                     # discover every task
mise run <task> --help         # a task's flags
mise run check --step eslint   # one hk step for a short feedback loop (--skip-step skips one)
```

Prefer `mise run <task>` over calling a tool directly so local runs, hooks, and CI stay in sync.

## Git hooks (hk)

Commits run [hk](https://hk.jdx.dev) commit gates on staged files, and pushes run push gates and tests; CI runs the lint gates as `mise run check`, so a green commit is not yet a green CI. Fix failures with `mise run check --fix`. Do not disable steps to push a commit through; `git commit --no-verify` skips hooks for a WIP commit. `mise run setup` runs `mise install`, which installs the hooks; on Git 2.54+ they live in git config, so an empty `.git/hooks/` does not mean there are no hooks.

## Releases

Merging to `main` with a bump label (`major`, `minor`, or `patch`) tags, builds the `.alfredworkflow`, attests provenance, and publishes a GitHub Release. Use `skip-release` when the change should not cut a version. Category labels (`feature`, `bug`, `docs`, `ci`, and others) only group the generated notes. To cut a manual RC, trigger the Release workflow in Actions with `prerelease: true`.

## Project notes

- `src/` holds the workflow source (`index.js`, `utils/`, `info.plist`, `icon.png`). `mise run deps` vendors `run-node` into `src/node_modules/`; `mise run build` zips `src/` (source and `node_modules`) into the `.alfredworkflow`. Git ignores `src/node_modules/`, so hk skips it; never edit or lint it.
- `info.plist` carries a placeholder version (`1.3.37`). `mise run build --version vX.Y.Z` stamps the real version into a throwaway copy at build time, then restores the placeholder so the tree stays clean.
- `mise run clean` removes `build/` and `src/node_modules/`.
- `prettier` formats JS and JSON, and `eslint` lints JS using `.config/eslint.config.js` (self-contained, with no plugin requires, because eslint runs from a mise install off the project's module path).

## Extending the setup

Edit the config instead of adding ad-hoc scripts, run `mise fmt` after editing `mise.toml`, then run `mise run check`:

- `mise.toml` is the source of truth for `[tools]`, `[env]`, `[vars]`, `[tasks]`, `[hooks]`, `[doctor]`, and `[settings]`.
- `mise.lock` (and sidecars under `.mise/locks/`) records resolved versions and checksums. Commit them and regenerate with `mise lock` after a `[tools]` change (the `mise-lock` commit gate fails until you do).
- `.config/mise/` holds project-local state, including the gitignored setup stamp that `setup`, the `enter` hook, and `mise run doctor` read. `.config/mise/tasks/shared.toml` holds tasks shared across repos (`mise.toml` links to it via `[task_config] includes`): do not edit it. Repo-specific file tasks live beside it in `.config/mise/tasks/`.
- `.config/hk.pkl` defines the pre-commit, pre-push, and `check` pipelines (`commitGates`, `pushGates`, `testGates`). Linter configs live beside it in `.config/`.

For tool, task, and hook syntax, see the [mise](https://mise.jdx.dev) and [hk](https://hk.jdx.dev) docs.
