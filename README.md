# The Citadel

![Version](https://img.shields.io/github/v/release/mahtamun-hoque-fahim/The-Citadel?style=flat-square&color=d4a84b)
![License](https://img.shields.io/github/license/mahtamun-hoque-fahim/The-Citadel?style=flat-square)
![Stars](https://img.shields.io/github/stars/mahtamun-hoque-fahim/The-Citadel?style=flat-square)

An order of Claude skills, each made for one job in building a Next.js site, all answering to a single compass.

**Website:** [mahtamun-hoque-fahim.github.io/the-citadel-site](https://mahtamun-hoque-fahim.github.io/the-citadel-site/) (source: [the-citadel-site](https://github.com/mahtamun-hoque-fahim/the-citadel-site))

Each `.zip` is one self-contained skill: a folder with `SKILL.md` and, for some, `references/`, `scripts/` and `tests/`. Pushed by Claude on request. Say "update skills" in a Claude session to refresh this repo with the latest versions from `/mnt/skills/user/`.

## Install

**Claude apps:** download a `.zip`, open Settings in Claude, find Skills, and upload it. Install `compass` first: it routes to the rest.

**Claude Code:** unzip each skill into `~/.claude/skills/`.

```bash
git clone https://github.com/mahtamun-hoque-fahim/The-Citadel
cd The-Citadel
for z in *.zip; do unzip -o "$z" -d ~/.claude/skills; done
```

## Contents (34 skills)

| Phase | Skills |
|---|---|
| Router | compass |
| Pre-build | singularity, chameleon, tree-man, club-web-planner, council, repo-maintainer |
| Build | task-planner, navigator, oracle, plainsight, ui-ux-designer, aria, harbinger, motion-hive, next15builder, next16builder, mahtamun-fullstack |
| Post-build | waterborne, refinery, visualizer, valley-of-death, sentinel, warden, airborne, humanizer, cave-man |
| Stuck | next15debugger, next16-debugger, nextjs15-for-cf, nextjs16-for-cf |
| Deploy | gh-meta, ticket-checker |
| Reference | apple-design (gesture physics, materials, optical sizing; read on demand, not a pipeline step) |

## The pipeline

Before the build: singularity, chameleon (the look), tree-man (routes), Council PRE, repo-maintainer, gh-meta INIT, task-planner.

After the build (gates must pass before the next step):

```
waterborne [gate] → motion-hive → build gate → refinery → visualizer → aria audit
→ valley-of-death [gate] → sentinel [gate] → warden [gate] → airborne → humanizer
→ cave-man → motion-hive touch-up → re-gate → Council POST → gh-meta RELEASE → ticket-checker
```

Ask compass "which skill should I run?" at any point.

## Releases

See [Releases](https://github.com/mahtamun-hoque-fahim/The-Citadel/releases) for what changed in each version.

## License

[MIT](LICENSE). See [CREDITS.md](CREDITS.md).
