# obsidian-question-creator-skills-khoatrink

A Claude skill for building exam-style practice questions from study sources (notes, coursebooks, exam guides, past papers) as **KLE CBE Study Engine** `playable-quiz` Markdown for Obsidian.

## What it does

- Ranks sources (exam guide > official guidance > coursebook > notes) and flags conflicts.
- Mirrors the real exam format: standalone MCQs, case scenarios with several questions, Roman-numeral statement sets, "which is incorrect" questions.
- Writes a three-part explanation for every question: why the answer is correct → source → why each other option is wrong. Calculation questions get a working table with a Note column covering every item.
- Spells out every list, Act or rule an explanation relies on (e.g. the full GST blocked input tax list, the Fourth Schedule, what the Work Injury Compensation Act requires): every item with its exceptions, a "This question" column, how to apply it, and common traps.
- Verifies arithmetic, parses files with the plugin's own parser, checks answer letters and balances answer positions.
- Edits quiz files already in use without losing plugin progress (only explanations change; anything that would reset progress is confirmed first).

## Install

Copy the `obsidian-question-creator-skills-khoatrink/` folder (containing `SKILL.md`) into your Claude skills directory, or upload it as a skill in Claude.

## Related

- Plugin: [trinhten1309-cyber/obsidian-study-plugin](https://github.com/trinhten1309-cyber/obsidian-study-plugin)
