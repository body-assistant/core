# Instructions for AI agents: core

Body Assistant is an open source health tracking platform that is yours and runs wherever you decide. Read `README.md` for the idea and the goals.

## State and decisions

Only what is listed here is approved. If something is missing, ask. Only Angel, the maintainer, approves changes to this section.

- **Now:** idea stage. This repo holds the README, its translations and the contributing guide. There is no app code yet, so there is nothing to build, run or test.
- **First:** manual tracking and automatic sync, with equal priority. After that, dashboards and AI.
- **License:** AGPL-3.0 for core. Official modules in their own repos may use Apache-2.0.
- **Not decided:** tech stack, architecture, data model, dates.

## Rules

1. **Do not commit or push before the person you work for has seen the change and said OK.** An OK covers only the change that was shown.
2. **Do what was asked, nothing more.** Do not add features, plans, technologies or promises that Angel has not approved. Text written by an agent is not approved just because it is already in a file.
3. **No app code without an approved spec.** A spec is one file, `docs/specs/<name>.md`: what we build, why, what is left out and how we check it. It is a draft until Angel approves it. Do not start one unless asked.
4. **Never add real health data**, secrets or personal details to files, issues or commits. Use made-up values.
5. **Do not write that Body Assistant diagnoses, treats or prevents anything.** It won't replace your doctor.
6. **Be honest about status.** Do not describe planned things as if they exist.

## Writing

For the README and the contributing guide:

- First person, honest, a bit informal, short sentences. It is Angel's voice, so no marketing tone.
- Keep Angel's own phrases, such as "at least 1 person (me)" and "Let's talk!".

Specs and agent files use plain, neutral English.

## Translations

- `docs/i18n/README.bg.md` is Angel's own text, not a translation. Never rewrite it from English. If the two differ in meaning, ask.
- All other languages are translated from the English `README.md` and live in `docs/i18n/README.<code>.md`.
- Update translations when asked, not on every edit. If your change makes them out of date, say which ones.
- Keep the same sections, order and links in every language. Links from `docs/i18n/` to the root start with `../../`.
- Do not translate: Body Assistant, Home Assistant, AI First, AI Insights, AI Skills, AI Health Skills, PWA, SDD, IoT.
- Keep the note that a translation is not reviewed until a native speaker has reviewed it. Never remove it yourself.
- A correction from a native speaker wins over an AI translation. Do not overwrite it.
- A new language also needs a link in the language menu of every README.

## License

AGPL-3.0, see `LICENSE`. Do not add code or text whose license does not allow this.

## These files

`AGENTS.md` is the only place for instructions. `CLAUDE.md` and `GEMINI.md` only point to it, so do not add rules there.
