# AGENTS.md

## Toolchain (mise)

This project uses [**mise**](https://mise.jdx.dev) to pin tools, expose tasks, and wire git hooks. `mise.toml` is the source of truth. Don't install tools by hand or add ad-hoc scripts; add a mise tool or task instead.

**Setup** (once, and per new worktree): `mise run setup`.

**Run via mise.** The git hooks run `mise run check` and tests; run them by hand outside the hooks, and run `mise run check` before calling work done. A few examples, not the full list:

```sh
mise run check                 # all linters/formatters/validators (alias: lint); add --fix to auto-fix
mise run test                  # fast tests (placeholder — none yet)
mise run build                 # zip src/ into the .alfredworkflow (--version stamps info.plist)
mise tasks                     # discover every task
mise run <task> --help         # a task's flags
mise run check --step eslint   # one hk step for a short feedback loop (--skip-step skips one)
```

Prefer `mise run <task>` over calling the tool directly, so local, hooks, and CI stay in sync.

## Git hooks (hk)

Commits run [hk](https://hk.jdx.dev) commit gates on staged files, and a push runs the push gates and tests; CI runs the lint gates as `mise run check`, so a green commit is not yet a green CI. Fix failures with `mise run check --fix`. Don't disable steps to push a commit through; `git commit --no-verify` skips hooks for a WIP commit. `mise run setup` runs `mise install`, which installs the hooks; on Git 2.54+ they live in git config, so an empty `.git/hooks/` does not mean there are no hooks.

## Releases

Merging to `main` with a bump label (`major` / `minor` / `patch`) tags, builds the `.alfredworkflow`, attests provenance, and publishes a GitHub Release. Use `skip-release` when the change should not cut a version. Category labels (`feature`, `bug`, `docs`, `ci`, …) only group the generated notes. Manual RC: Actions → Release → `prerelease: true`.

## Project notes

- `src/` holds the workflow source (`index.js`, `utils/`, `info.plist`, `icon.png`). `mise run deps` vendors `run-node` into `src/node_modules/`; `mise run build` zips `src/` (source + node_modules) into the `.alfredworkflow`. `src/node_modules/` is gitignored (and therefore skipped by hk); never edit or lint it.
- `info.plist` carries a placeholder version (`1.3.37`). `mise run build --version vX.Y.Z` stamps the real version into a throwaway copy at build time, then restores the placeholder so the tree stays clean.
- `mise run clean` removes `build/` and `src/node_modules/`.
- JS lint/format: `prettier` (JS/JSON) + `eslint` (flat config at `.config/eslint.config.js`, self-contained — no plugin requires, since eslint runs from a mise-managed install off the project's module path).

## Extending the setup

Changing tools, tasks, env, mise hooks, or pre-commit hooks? Edit the config, don't bolt on scripts, run `mise fmt` after editing `mise.toml`, then run `mise run check`. Where things live:

- **`mise.toml`**: the source of truth for `[tools]`, `[env]`/`[vars]`, `[tasks]`, `[hooks]`, `[doctor]`, and `[settings]`.
- **`mise.lock`** (and sidecars under `.mise/locks/`): resolved versions plus checksums. Commit them; regenerate with `mise lock` after a `[tools]` change (the `mise-lock` commit gate fails until you do).
- **`.config/mise/`**: project-local state, including the gitignored setup stamp that `setup`, the `enter` hook, and `mise run doctor` read. `.config/mise/tasks/shared.toml` holds tasks shared across repos (`mise.toml` links to it via `[task_config] includes`): do not edit it. Repo-specific tasks that outgrow TOML live beside it in `.config/mise/tasks/` as executable file tasks.
- **`.config/hk.pkl`**: the pre-commit and `check` pipeline (linters and formatters, in Pkl). Add a lint step to `commitGates` or `pushGates` here; linter configs live beside it in `.config/`.

For tool, task, and hook syntax, see the [mise](https://mise.jdx.dev) and [hk](https://hk.jdx.dev) docs.
