# AGENTS.md

`mlops-coding-skills` packages the [MLOps Coding Course](https://mlops-coding-course.fmind.dev) methodology as seven reusable [Agent Skills](https://agentskills.io/home) verified against [mlops-python-package](https://github.com/fmind/mlops-python-package).

## Principles

- **One skill per chapter, grounded in reference code**: Keep each `mlops-*/SKILL.md` scoped to one course chapter (cross-referencing rather than duplicating) and verify every command against `mlops-python-package` before documenting it.
- **Strict Agent Skills frontmatter**: Match `name` (`^[a-z0-9-]+$`) to the folder name, keep `description` (`<capability>. Use when <trigger>.`) `<= 240` chars, and include `license: MIT` plus `metadata` (`author`, `source`, `created`, `updated`). Both offline `check:frontmatter` and `check:skills` (`gh skill publish --dry-run .`) must pass.
- **Consistent Markdown**: Use `1.` ordered lists and let `dprint` format all config and Markdown (`textWrap: never`).

## Commands

- **Install**: `mise install && mise run install`
- **Format**: `mise run format` (`dprint`)
- **Full gate**: `mise run all` (format and check: `dprint`, workflows, `gitleaks`, `trivy`, `check:frontmatter`, `check:skills`; list all via `mise tasks`).

## Layout

- **`mlops-*/SKILL.md`**: Seven course skills (`initialization`, `prototyping`, `industrialization`, `validation`, `automation`, `collaboration`, `observability`).
- **Tooling & docs**: `mise.toml`, `lefthook.yml`, `dprint.jsonc`, `trivy.yaml`, `cliff.toml`, and [README.md](README.md); community, conduct, PR template, and security defaults inherit from `fmind/.github`.
