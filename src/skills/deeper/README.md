# deeper

Felix Rieseberg's prompt from the "Depth" section of
[How to be more ambitious: A tutorial for humans with models][1]
(October 13th 2026),
as packaged by [`sammcj/agentic-coding`'s `deeper` skill][2].

[1]: https://felixrieseberg.com/how-to-be-more-ambitious-a-tutorial-for-humans-with-models/
[2]: https://github.com/sammcj/agentic-coding/blob/b20f6643a7888f1d8f6baacd2ba7dd63018ac506/Skills/deeper/SKILL.md

## Install

We vendor this skill with the `skillshare` CLI, so there's no `SKILL.md` in this repo.

```bash
skillshare install github.com/sammcj/agentic-coding/tree/b20f6643a7888f1d8f6baacd2ba7dd63018ac506/Skills/deeper -g
skillshare sync -g
```

## Workflow

The skill sets `disable-model-invocation: true`,
so harnesses that honor it run the skill only when you invoke it (e.g. `/deeper`).
You don't need to start a new conversation.

1. Manually invoke the skill with the task after it: `/deeper make the Q3 review deck from q3.xlsx`.
   Note the skill opens with "I want a deeper version of this task",
   and the text after the skill name is what "this task" refers to.
   With no text after `/deeper`, "this task" means whatever was being discussed.
2. The agent answers the four items, then writes the rewritten prompt.
3. Run the rewritten prompt one of several ways:
   - Same conversation: ask the agent to run the rewritten prompt, giving it further feedback first if needed.
     The answers are then in context.
   - Rewind: copy the rewritten prompt, rewind the conversation to before the skill invocation,
     and send the rewritten prompt in its place.
     This edits the conversation, removing the skill invocation and the agent's answers.
   - Fresh: start a new conversation with the rewritten prompt, or hand it to another agent or tool.
     Check first that the rewritten prompt doesn't rely on files or decisions mentioned only in the old conversation.

## Alternatives

Other skills that incorporate the prompt from the linked article:

<!-- pyml disable line-length -->

| Skill                                                                                                                                                     | Differences from original prompt                                                                   | Non-frontmatter word changes |
| --------------------------------------------------------------------------------------------------------------------------------------------------------- | -------------------------------------------------------------------------------------------------- | ---------------------------- |
| [`davidondrej/skills` `better-prompt`](https://github.com/davidondrej/skills/blob/ad5bedde50a6e92229d04938c4af263755a1c36e/skills/better-prompt/SKILL.md) | None, it keeps the original single paragraph instead of a numbered list.                           | +0/-0                        |
| [`cursor/plugins` pstack `sharpen`](https://github.com/cursor/plugins/blob/bf0c7cd80abdbf7fe47b634978a7d1b4071f71a7/pstack/skills/sharpen/SKILL.md)       | The prompt, plus its own paragraph on prototyping choices an experiment can settle.                | +41/-0                       |
| [`DannyMac180/skills` `be-ambitious`](https://github.com/DannyMac180/skills/blob/a4e95dddae3015971397c61923175950a9fa2f76/be-ambitious/SKILL.md)          | The prompt, plus its own examples of expert moves and a list of trigger phrases.                   | +388/-0                      |
| [`robonuggets/be-ambitious`](https://github.com/robonuggets/be-ambitious/blob/dc116a3ebd8cf772e4d0930626f67369bd60399d/SKILL.md)                          | Altitude, Depth, and Range as agent steps, plus its own rules, a worked example, and paraphrasing. | +1679/-0                     |

<!-- pyml enable line-length -->
