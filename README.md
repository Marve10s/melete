# Melete

Agent skills, named for Melete — the Boeotian muse of practice. Skills are practiced.

These are working skills for coding agents (Claude Code, Codex CLI, and anything else that reads `SKILL.md` files). Each lives in `skills/<name>/SKILL.md` with YAML frontmatter whose `description` doubles as the auto-trigger.

## Skills

| Skill | What it does |
| --- | --- |
| [`babysit-pr`](skills/babysit-pr/SKILL.md) | Owns a pull request until CI is green and review threads are cleared — autonomous fix/push/resolve loop with explicit stop conditions. |
| [`file-pr`](skills/file-pr/SKILL.md) | Commits, pushes, and opens one ready-for-review PR with an outcome-focused title and description; one-shot authorization semantics. |
| [`clean-stale`](skills/clean-stale/SKILL.md) | Inventory-first deletion of stale worktrees, clones, build artifacts, and dead branches, with verified-safe classes and a freed-space report. Encodes the stale-remote-refs and worktree-ownership gotchas that make naive cleanup lose work. |
| [`cavetail`](skills/cavetail/SKILL.md) | Terse-prose + minimal-code mode: Caveman communication rules combined with [Ponytail](https://github.com/DietrichGebert/ponytail) (MIT) at selectable intensity. |
| [`effect-ts-practices`](skills/effect-ts-practices/SKILL.md) | Effect-first TypeScript defaults: errors, services, Layers, runtime schemas, logging, tests, Effect Atom. |

## Install

Symlink into every harness you use — a skill that resolves in only one harness is an installation bug:

```sh
git clone https://github.com/Marve10s/melete
for s in melete/skills/*/; do
  ln -s "$(realpath "$s")" ~/.claude/skills/$(basename "$s")
  ln -s "$(realpath "$s")" ~/.codex/skills/$(basename "$s")
done
```

## Design notes

- Descriptions are written to auto-route on natural phrasing, hedged forms included ("I think we might file a PR"). If you find yourself invoking a skill by name, its description needs work, not your habits.
- When a skill wraps another skill or an upstream source, the source text is vendored verbatim with attribution — paraphrase silently drops the constraints that made the original work.
- Skill documents are code: every command, path, and behavioral claim gets verified against a real environment before it ships.

## Upstream skills worth installing alongside

Not republished here because they are not mine to relicense:

- [cursor/plugins → pstack](https://github.com/cursor/plugins/tree/main/pstack/skills) — `unslop`, `reflect`, `recall`, `blast-radius`, `why`, `architect`, the `principle-*` set, and more.
- [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) — the lazy-senior-developer code discipline `cavetail` builds on.

## License

MIT for everything original here. `cavetail` incorporates Ponytail (MIT, © Dietrich Gebert) with attribution.
