# Melete

My personal agent-skills config, named for Melete, the Boeotian muse of practice. Skills are practiced.

This is the working set I run across Claude Code and Codex CLI. A lot of it is copied or adapted from other devs and creators; credit and sources below. Treat the repo as a config mirror you can raid, not a curated product.

Each skill lives in `skills/<name>/SKILL.md` with YAML frontmatter whose `description` doubles as the auto-trigger.

## Original skills

Written for my own workflow, generalized for reuse:

- `babysit-pr` owns a pull request until CI is green and review threads are cleared: an autonomous fix, push, and resolve loop with explicit stop conditions.
- `file-pr` commits, pushes, and opens one ready-for-review PR with an outcome-focused description, under one-shot authorization semantics.
- `clean-stale` deletes stale worktrees, clones, artifacts, and dead branches with an inventory-first protocol. It encodes the stale-remote-refs and worktree-ownership gotchas that make naive cleanup lose work.
- `cavetail` combines terse Caveman prose with [Ponytail](https://github.com/DietrichGebert/ponytail)'s minimal-code discipline at selectable intensity.
- `effect-ts-practices` sets Effect-first TypeScript defaults: errors, services, Layers, runtime schemas, logging, tests, Effect Atom.
- `html-reports` makes agents deliver reports, plans, and audits as rich single-file HTML with export buttons, distilled from Thariq Shihipar's [post on HTML artifacts](https://claude.com/blog/using-claude-code-the-unreasonable-effectiveness-of-html).
- `sub-agents`, `meeting-update`, `diagnose`, `grill-me`, `grill-with-docs`, `improve-codebase-architecture`, `write-a-skill`, `zoom-out`, `to-issues`, `to-prd`, `triage`, `copywriting`, `social-writer`, `post-writer-sms`, `notion-cli`, `codex-imagen`, `find-skills`, `setup-matt-pocock-skills`.

## Copied and adapted from others

Vendored because I use them daily. Copyright stays with their authors; see each upstream for licensing.

- From [cursor/plugins pstack](https://github.com/cursor/plugins/tree/main/pstack/skills): `unslop`, `no-comments`, `reflect`, `recall`, `blast-radius`, `why`, `architect`, `automate-me`, `create-verification-skill`, `tdd`, `principle-build-the-lever`, `principle-encode-lessons-in-structure`, `principle-guard-the-context-window`, `principle-prove-it-works`. Vendored at commit `195d935`, activation adjusted for auto-routing.
- From [DietrichGebert/ponytail](https://github.com/DietrichGebert/ponytail) (MIT): the Ponytail rules inside `cavetail`.
- The `threejs-*` set and `caveman` came from community skill packs; if you recognize your work here and want different attribution or removal, open an issue.

## Install

Symlink into every harness you use. A skill that resolves in only one harness is an installation bug:

```sh
git clone https://github.com/Marve10s/melete
for s in melete/skills/*/; do
  ln -s "$(realpath "$s")" ~/.claude/skills/$(basename "$s")
  ln -s "$(realpath "$s")" ~/.codex/skills/$(basename "$s")
done
```

## Design notes

- Descriptions are written to auto-route on natural phrasing, hedged forms included ("I think we might file a PR"). If you find yourself invoking a skill by name, its description needs work, not your habits.
- When a skill wraps another skill or an upstream source, the source text is vendored verbatim with attribution. Paraphrase silently drops the constraints that made the original work.
- Skill documents are code. Every command, path, and behavioral claim gets verified against a real environment before it ships.

## License

MIT for my original content. Vendored skills remain the property of their authors under their own licenses, as noted above.
