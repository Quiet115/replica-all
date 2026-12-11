# replica-all

One Claude Code skill, `/replica-all`, that runs the eleven `replica-*` skills in a fixed order, in the style of [`app-pipeline`](https://github.com/Quiet115/app-pipeline): one phase at a time, with checkpoints between them.

```
recon → architect → design → build → backend → test → diff → entrepreneur → brand → launch → deploy
```

Spanish version: [README.es.md](README.es.md). The skill comes in two languages, English and Spanish: you pick one when you install it (see [Install](#install)).

## Requirements

This skill only directs the work. The eleven `replica-*` skills from [Jakeschincariol/replica-skill](https://github.com/Jakeschincariol/replica-skill) (MIT, by Jake Schincariol) (`replica-recon`, `replica-architect`, `replica-design`, `replica-build`, `replica-backend`, `replica-test`, `replica-diff`, `replica-entrepreneur`, `replica-brand`, `replica-launch`, `replica-deploy`) are **not included** and must be installed separately. `replica-all` is an independent add-on and is not affiliated with that project; a proposal to include it upstream is open as [pull request 60](https://github.com/Jakeschincariol/replica-skill/pull/60). If one is missing, the skill says so and does that phase by hand.

## What it does

- Loads each skill only in its own phase, never all at the start.
- Keeps progress in `replica/ALL.md` (phases, decisions, gaps, pending items), so a new session can resume with `/replica-all`.
- Two kinds of checkpoint: a clarification round when a finding changes the course, and a pause after every phase to continue, save and stop, or change something.
- Reads `AGENTS.md` / `CLAUDE.md` first: if they fix the platform or language, those win over the web SaaS defaults of the `replica-*` skills.
- A gap review at the end of each phase.
- A parity loop: if `replica-diff` finds missing must-have features, it goes back to build and test (at most twice).
- Clean room: it rebuilds features and flows, never someone else's code, assets, copy, fonts, logos or music.
- Never does anything outward-facing without an explicit yes in the chat: publishing or deploying, domains, real payments, accounts and keys, messages on your behalf, installing on your devices.
- Ends with `replica/RESUMEN.md`: what was done, status per phase, what was verified and what was not, what is pending your OK.

## Install

Pick the language you want and copy that folder into your skills folder:

```bash
# English
cp -r en/replica-all ~/.claude/skills/

# Spanish
cp -r es/replica-all ~/.claude/skills/
```

Install only one of them (both are named `replica-all`). Then type `/replica-all`. It only runs when you type it (`disable-model-invocation`). The skill talks to you in your own language whichever version you pick; the version only sets the language of its instructions.

## License

MIT, see [LICENSE](LICENSE).
