# grilling

A Claude Code skill that interviews you about a plan, a decision or an idea until nothing is left silently assumed.

This is a modified version of the `grilling` skill from [mattpocock/skills](https://github.com/mattpocock/skills), based on commit [`86cba45`](https://github.com/mattpocock/skills/commit/86cba45f4244b2545112d13e77ba82eb2bfad325).

## What changes from the original

The original writes its questions as text in the chat. This version asks them through Claude Code's `AskUserQuestion` dialog:

- One dialog per round, with up to 4 questions. The ones that unblock the most come first.
- Each question has 2 to 4 options, with the recommended answer first.
- Each question can be understood on its own, without scrolling back through the chat.
- Several options can be selected when they can be combined.

The recommended option is labelled "(Recommandé)", in French. Change that word in `SKILL.md` if you work in another language.

## Install

```sh
git clone https://github.com/wael-chatoui/grilling.git ~/.claude/skills/grilling
```

Then type `/grilling` in Claude Code, followed by the plan to examine.

## License

MIT. The original is copyright (c) 2026 Matt Pocock. See [LICENSE](LICENSE).
