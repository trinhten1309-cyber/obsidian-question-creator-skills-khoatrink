---
name: obsidian-question-creator-skills-khoatrink
description: Build exam-style practice questions from study sources (notes, coursebooks, past papers) as KLE CBE playable-quiz Markdown, with detailed three-part explanations and verified answers.
---

# Obsidian question creator

Turn study material (lecture notes, coursebooks, exam guides, past papers, official guidance) into practice questions that run in Khoa's Obsidian plugin **KLE CBE Study Engine** (`playable-quiz` blocks). Works for any subject: SCAQ Singapore Taxation, ACCA papers, or other courses.

Talk to Khoa in Vietnamese. Write the quiz content (prompts, options, explanations) in the language of the exam (English for ACCA and SCAQ), using that exam's own technical terms.

## 1. Before writing: gather and rank the sources

1. List every source available: project notes, coursebook (often a large Markdown or PDF), exam or study guide, real past papers or practice papers (often screenshots), and official guidance (e.g. IRAS, IFRS).
2. Decide which source wins when they conflict. Usually: **exam guide for this sitting > official guidance > coursebook > lecture notes**. Notes and coursebooks can be out of date. Check every rate, threshold and date against the exam guide, and note any conflict.
3. Read the exam guide's scope: which law, year or standard is examined, and what is excluded. Read its appendix and note which figures candidates are given in the exam and which they must memorise.
4. Look at real exam questions (screenshots or PDFs) before designing anything. Copy their **format**, not their content:
   - number of options (usually A to D);
   - standalone questions (like ACCA Section A) versus case scenarios with several questions on the same facts (like ACCA Section B);
   - Roman-numeral statement sets ("I and III", "II, III and IV");
   - "which is incorrect / false" questions;
   - numeric answers listed in ascending or descending order.

## 2. Question design rules

- **Test understanding through situations, not recall of labels.** Never ask "what does section X / IAS Y cover" or "match each item to the limb of section Z". Give a situation and ask what happens, or ask about the theory in an applied way. Section numbers may appear in explanations, or in prompts only as the name of a procedure (e.g. "a section 24 election").
- **Use coursebook examples only when they are clear and correct.** Re-check their arithmetic. Skip or flag examples with errors, missing facts, or answers that depend on assumptions not stated. Prefer writing your own clean scenario that tests the same point.
- **Follow the coursebook's method for computations**, not just its rule (e.g. a cap applied asset by asset rather than by splitting one asset's cost). If your method differs from a worked example, the answer will differ.
- **Each question has exactly one defensible answer.** If an outcome depends on an unsettled rule, change the facts or drop the question.
- **Distractors come from real mistakes**: ignoring a cap, using last year's rate, wrong order of deductions, mixing up two similar rules, forgetting an item. Every distractor must be explainable.
- **Difficulty runs from easy to hard.** Default structure for 50 questions per chapter, in 6 blocks:

| Level | Blocks |
|---|---|
| 🟢 Level 1 — Foundation | 15 standalone questions |
| 🟡 Level 2 — Intermediate | 10 standalone questions + 1 case scenario (5 questions) |
| 🔴 Level 3 — Advanced | 2 case scenarios (5 questions each) + 10 standalone questions |

- **One case scenario per block.** The scenario is a quiz-level field, so each case needs its own `playable-quiz` block.

## 3. Explanation structure (required for every question)

```
**✅ Answer: X — <value or short label>**

**Why it is correct.** <the rule, applied to these facts, step by step>

**📚 Source.** <coursebook paragraph / official guide / exam guide page / past-paper question>

**❌ Why the other options are wrong.**
- **A** — <the specific mistake behind this option>
- **B** — ...
```

- For Roman-numeral questions, judge **every** statement (I — correct because…, II — incorrect because…) and then say why each wrong option fails.
- **Calculation questions:** show the working as a table with a **Note** column on the right, covering **every** item in the facts, including items that need **no adjustment**. Then add a "Reasons in detail" list (i., ii., iii. …) explaining each note. Never leave an item unexplained.
- When two similar rules exist (e.g. two different "100% write-off" rules), add a short comparison table.
- Put tables and prose in separate blocks. Never put explanations or definitions in code blocks. Never use Mermaid.
- When a rule changed recently, say which version applies to the examined year.

### Spell out every list, Act or rule the explanation relies on

Khoa wants to see **what is on the list and when it applies**, not just its name. Whenever an explanation names a statutory list, schedule, Act, section, regulation, scheme or concession (e.g. GST blocked input tax under regulations 26 and 27, the Fourth Schedule, the Work Injury Compensation Act, a collective agreement under the Industrial Relations Act, s 10(1), s 15, a s 24 election, s 10D, the foreign-sourced income exemption, NSman relief), do not stop at the name. Add a box headed `**📋 <rule> in full**` just before the **📚 Source** line:

- **The whole list, not only the items in the question**, one row per item, with its exception or scope (e.g. "medical insurance: claimable only if obligatory under the WICA or a collective agreement").
- **For an Act, scheme or election:** what it requires, who it covers (thresholds such as "$2,600 a month"), when it is available, and its effect, so it is clear in which cases the rule changes the answer.
- **A "This question" column** marking which items appear in the question (✓ option or statement letter plus a few words), and `—` for the rest.
- **"How to apply it in a question"** steps, plus the signal words in the facts that point each way (e.g. "required by law", "under the collective agreement" → claimable; "optional", "voluntary", "staff and their families" → blocked).
- **Common traps:** items that look similar but are not on the list, and contrasts with a neighbouring rule (exempt v zero-rated, deemed supply v non-supply).

Also:

- Never leave a list the answer depends on as "e.g." or "including". Give it in full, or say which source lists it in full.
- Take the list from the most current source (exam guide appendix > official guidance such as IRAS or MOM > coursebook > notes) and cite it in **📚 Source**. Flag any difference between Khoa's notes and the official list.
- Every question is read on its own, so repeat the full box in each question that relies on the rule. Where a list is only mentioned in passing (e.g. "all input tax except blocked input tax"), a compact one-paragraph version is enough.
- Write the content as reusable blocks (one per rule) in the editing script, so the same wording is used in every question.

## 4. Plugin format (KLE CBE playable-quiz)

```yaml
quiz:
  id: <subject>-<chapter>-v1-1-foundation
  title: <Chapter> · 🟢 Level 1 — Standalone MCQs
  contentVersion: 1
  mode: one-at-a-time
  passingScore: 60
  persistAnswers: true
  description: |-
    <one line>
  scenario: |-
    <case facts, Markdown tables allowed — case blocks only>
  questions:
    - id: <short-unique-id>
      type: multiple-choice
      section: A
      prompt: |-
        <question>
      options:
        - { id: a, text: "A. ..." }
        - { id: b, text: "B. ..." }
        - { id: c, text: "C. ..." }
        - { id: d, text: "D. ..." }
      correctAnswer: b
      explanation: |-
        <three-part explanation>
```

- Wrap the YAML in a fenced block whose language is `playable-quiz`. Several blocks per note are fine.
- The plugin shows option text as plain text and does not shuffle options, so put the letter inside the text ("A. …") and refer to letters in explanations.
- Other supported types: true-false, multiple-select, reorder, matching, short-text, numeric, numeric-choice, statement-grid, statement-matrix, numeric-matrix, table-choice, dropdown-choice. Use them only when they fit the real exam format.
- **YAML pitfalls:** use `|-` block scalars for every prompt, scenario and explanation; quote option text with double quotes and avoid double quotes inside it; a plain scalar ending in `:` breaks parsing.
- Note frontmatter, an H1 title, an info callout (format, law/year, explanation structure, sources), then level headings (🟢 / 🟡 / 🔴).

## 5. Verification (before handing anything over)

1. **Arithmetic:** recompute every numeric answer and every numeric distractor in Python. Confirm each distractor really comes from the mistake its explanation names.
2. **Parser check:** validate the files with the plugin's own parser (bundle the plugin's parser with esbuild from the plugin repo, then parse every block). Every block and question must parse.
3. **Consistency check (script):** for each question, the "Answer: X" in the explanation must equal `correctAnswer`; the "why wrong" list must not include the correct letter; options must be A to D in order.
4. **Answer balance:** count correct letters per file. If skewed, swap option positions for non-numeric questions and re-letter the explanation (swap every `**X**` reference and the "Answer: X" line), keeping numeric options in order. Re-run step 3.
5. **Source check:** re-check any rate, threshold or date against the exam guide; record which source each fact came from.
6. **List completeness check:** search every explanation for words that name a rule or list ("blocked", "listed", "Schedule", "Act", "section", "regulation", "scheme", "concession", "e.g.", "including"). Each hit must either have a full 📋 box (section 3) or be a passing mention with the compact version.

## 6. Editing files Khoa is already using (keep his progress)

The plugin identifies saved progress by a **fingerprint** of each block: quiz `contentVersion` plus each question's id, type, prompt, answer key, options, rows, columns, marks, scoring and question version. **Explanations, titles, descriptions and scenarios are not in the fingerprint.**

- Changing only explanations (or scenario wording) keeps progress. Before writing back, prove that everything outside the explanation blocks is byte-identical to the current file.
- Changing a prompt, an option, the correct answer or `contentVersion` resets that block's progress (the old attempt is archived, not deleted). If a fix needs that, tell Khoa which block will reset and ask first.
- Work on the file in his vault folder itself: confirm its checksum matches your copy, edit a copy, validate it, then write it back with a modified-time guard. Touch only the files he names.
- Before writing back, copy the original files and the plugin's `progress.json` to a dated backup folder **outside the vault** with a `.bak` extension (a `.md` copy inside the vault would be parsed as a second quiz with the same ids). After writing, re-read `progress.json` and confirm each quiz still has its saved answers.
- When Khoa asks for a review first ("note lại, chưa sửa gì"), list the questions to change, grouped by chapter, with the question id and what is missing, and change nothing until he says so.

## 7. Delivering

- Send new files, or write edited files back to his folder, and say in one or two lines what changed.
- Report any source conflicts found (e.g. coursebook out of date versus the exam guide) and any answer you corrected.
- If you find an error in a question he has already been practising, explain the error and ask before changing anything that would reset progress.
