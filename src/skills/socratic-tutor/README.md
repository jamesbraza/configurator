# socratic-tutor

Jane Street's [socratic-tutor][1] skill,
with [fabianlange/socratic_tutor][2]'s changes for clearer questions, fairer grading,
and fewer detours from the core concept.

[1]: https://github.com/janestreet/agent_skills/blob/7c6715c29548a3b39d4a9545c698ee4fd17a7213/socratic-tutor/SKILL.md
[2]: https://github.com/fabianlange/socratic_tutor/commit/cc3419c60080031d8c2a49be9df7b7213806c814

## Install

We vendor this skill with the `skillshare` CLI, so there's no `SKILL.md` in this repo.

```bash
skillshare install github.com/fabianlange/socratic_tutor/tree/cc3419c60080031d8c2a49be9df7b7213806c814/socratic-tutor -g
skillshare sync -g
```

## Workflow

### Once per course: build the topic list

1. Start the agent from any folder.
   Starting from the course's folder saves typing the folder's path into the prompt.
2. Send:

   ```text
   Course folder: <course folder or the current working directory>

   In the course folder, find the lecture notes and the past exams,
   using file and folder names.
   If you can't tell whether a file is lecture notes, a past exam, or practice problems,
   ask me.
   From the past exams, list the terms and results I need to know,
   and for each theorem say which I need:
   the statement, how to apply the theorem, or the full proof.
   For material no past exam covers,
   judge what's tested from the recitations and problem sets.
   Show me the list and revise the list as I send changes,
   until I say the list is final.
   Then tutor me on the final list, mixing concept checks with exam-style problems.
   ```

3. Reply in the chat with changes to the list, such as topics to add, drop, or reorder,
   over as many messages as needed.
   When you have no more changes, say the list is final.
   The agent then starts tutoring with a few diagnostic questions.

### Between study sessions

This skill keeps no files or history.
To carry progress from one study session to the next, either:

- Continue the same conversation, or
- At the end of a session, type "save state" (a phrase this skill recognizes)
  and have the agent write the printed text to `tutor-state.md` in the course folder.
  Start the next session with "resume from tutor-state.md" so the agent reads the file,
  or with "resume from:" followed by the saved text.

## Alternatives

Other adaptations of Jane Street's skill:

<!-- pyml disable line-length -->

| Skill                                                                                                                                                                 | Differences from Jane Street's skill                                                                                         | Non-frontmatter word changes |
| --------------------------------------------------------------------------------------------------------------------------------------------------------------------- | ---------------------------------------------------------------------------------------------------------------------------- | ---------------------------- |
| [`nigeltheyounger/agent_skills`](https://github.com/nigeltheyounger/agent_skills/blob/296dcc7cddecb51c20eb8d746af939fa043a8ff8/skills/socratic-tutor/SKILL.md)        | Asks for a prediction with a confidence tag before teaching new material.                                                    | +154/-37                     |
| [`faruzzy/ai-dotfiles`](https://github.com/faruzzy/ai-dotfiles/blob/f78263361b3c50b24e009d73f539f2e650d6bc14/skills/socratic-tutor/SKILL.md)                          | Adds "saved progress": a progress file per topic, confidence ratings, and a review of known topics on resume.                | +379/-11                     |
| [`djsydney04/tutor`](https://github.com/djsydney04/tutor/blob/7c9e95facd63d90bbc48b24709283971b0aeec12/socratic-tutor/SKILL.md)                                       | Explains as soon as the learner is stuck, instead of withholding answers.                                                    | +519/-120                    |
| [`pikaOne1138/janestreet_agent_skills`](https://github.com/pikaOne1138/janestreet_agent_skills/blob/515de6eacdf3598fddcd734b2f6c7f2cd9e7aff4/socratic-tutor/SKILL.md) | Asks the learner's goals first, prefers university curricula and textbooks as sources, and makes review cards from mistakes. | +1021/-30                    |
| [`derwells/skills` `learn`](https://github.com/derwells/skills/blob/e6b0aafc106f88022c938b1e5081a748da0306cd/skills/learn/SKILL.md)                                   | Saved courses researched from syllabi and textbooks, plus question-writing references.                                       | +1255/-148                   |

<!-- pyml enable line-length -->
