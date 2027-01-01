# Druid, a persona for Claude

Druid is a design reviewer for native Android apps, and especially for the ones that started life on an iPhone. Give it a screen, a flow, a design or a pull request, and it says what isn't Android about it, which guideline says so, and what to use instead. It reports; it never changes your code.

[![Support on Patreon](.github/patreon.svg)](https://www.patreon.com/peterlada)

## Install

In Claude Code, from a terminal:

```bash
claude plugin marketplace add peterlada/persona-druid
claude plugin install persona-druid@persona-druid
```

Start a new session afterwards. There are no version numbers: every change on `main` is an update. To get the latest, run `claude plugin marketplace update persona-druid` and then `claude plugin update persona-druid@persona-druid`, or turn on auto-update for the marketplace under `/plugin` in Claude Code.

## Use

Ask in your own words:

- Ask Druid to review the onboarding flow in this project.
- Have Druid check whether this screen is an iPhone screen in disguise.
- Ask Druid which Material component fits a row of four one-tap answers.

Claude then hands the work to the `persona-druid:druid` agent. To use Druid in the current conversation instead, type `/persona-druid:druid`.

The persona is also a plain skill, in `skills/druid/`, for Claude apps that load skills but not agents.

## What's inside

| Path | What it is |
|---|---|
| `skills/druid/SKILL.md` | the persona: character, beliefs, how it reviews, how it reports |
| `skills/druid/references/` | notes on the guidelines, in our own words, each rule with the page it came from |
| `agents/druid.md` | a small agent that runs the persona in its own context |

## How current it is

The notes were read from Google's live pages on 27 December 2026, and the guidance changes often. Druid can check Android pages itself, with `curl`, if it is allowed to run commands and reach the network. The Material site needs a browser, so for those rules it may have to go by the notes, and it says so.

## Sources

The notes summarise Google's [Material Design](https://m3.material.io) and [Android developer guidance](https://developer.android.com/design), including the core and adaptive app quality guidelines. That work is Google's; these are our own shorter words, so check the linked page before relying on a rule. This project is unofficial, and is not connected with or endorsed by Google. Android and Material Design are trademarks of Google LLC.

## Licence

[MIT](LICENSE), for the persona and the notes in this repository. It doesn't cover the guidelines they refer to.

Other personas: [Pippin](https://github.com/peterlada/persona-pippin), [Archie](https://github.com/peterlada/persona-archie), [Miles](https://github.com/peterlada/persona-miles), [Gustave](https://github.com/peterlada/persona-gustave), [Charlotte](https://github.com/peterlada/persona-charlotte).
