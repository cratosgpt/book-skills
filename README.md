# 9 software engineering books turned into Claude skills

Nine free Claude Code skills, each inspired by a well-known software engineering book. No API key and nothing to connect. Made by [@cratosgpt](https://instagram.com/cratosgpt).

| Skill | Inspired by | What it does |
| --- | --- | --- |
| [`/clean-code`](skills/clean-code/SKILL.md) | Clean Code, Robert C. Martin | Makes code easier to read without changing what it does |
| [`/refactoring`](skills/refactoring/SKILL.md) | Refactoring, Martin Fowler | Removes duplication and code smells in small, tested steps |
| [`/clean-architecture`](skills/clean-architecture/SKILL.md) | Clean Architecture, Robert C. Martin | Separates business logic from frameworks and databases |
| [`/design-patterns`](skills/design-patterns/SKILL.md) | Design Patterns, Gang of Four | Picks the simplest pattern that fits, or tells you to skip it |
| [`/pragmatic-programmer`](skills/pragmatic-programmer/SKILL.md) | The Pragmatic Programmer, Andrew Hunt and David Thomas | Cuts overengineering, repeated rules and manual work |
| [`/data-intensive-apps`](skills/data-intensive-apps/SKILL.md) | Designing Data-Intensive Applications, Martin Kleppmann | Reviews schemas, slow queries, caching and data correctness |
| [`/system-design`](skills/system-design/SKILL.md) | System Design Interview, Alex Xu | Estimates load, finds bottlenecks and designs the simplest system that fits |
| [`/test-driven-development`](skills/test-driven-development/SKILL.md) | Test-Driven Development, Kent Beck | Builds features and fixes bugs test-first |
| [`/legacy-code`](skills/legacy-code/SKILL.md) | Working Effectively with Legacy Code, Michael Feathers | Adds tests around old code so you can change it safely |

## Install

Run this in your terminal. It needs [Node.js](https://nodejs.org) 22.20 or newer.

For every project:

```bash
npx skills@latest add cratosgpt/book-skills --skill '*' --agent claude-code --global --yes
```

For the current project only:

```bash
npx skills@latest add cratosgpt/book-skills --skill '*' --agent claude-code --yes
```

Then restart Claude Code and type `/clean-code` to check that it appears.

No Node.js? On Mac or Linux, copy the folders yourself:

```bash
git clone https://github.com/cratosgpt/book-skills.git
mkdir -p ~/.claude/skills
cp -R book-skills/skills/* ~/.claude/skills/
```

Or install it as a plugin inside Claude Code:

```
/plugin marketplace add cratosgpt/book-skills
/plugin install book-skills@book-skills
```

As a plugin, the names get a prefix, such as `/book-skills:clean-code`.

## Use it

```
/clean-code clean up src/orders/pricing.py without changing its behavior
/data-intensive-apps review our orders schema. The order history page takes 4 seconds to load
/legacy-code add a grace period to the late fee in billing/invoices.py. There are no tests
```

The code examples are in Python, but the instructions apply to any language.

## Grow on Instagram with AI

I'm opening Cratos Studio, a paid community with my AI workflows for reels. The waitlist is free: [cratosgpt.com](https://cratosgpt.com/?src=book-skills-github)

## About the books

These are original instructions inspired by the ideas in each book. They aren't official, and the authors and publishers haven't endorsed them. The books go much deeper, so read the ones you find useful.

## License

[MIT](LICENSE)
