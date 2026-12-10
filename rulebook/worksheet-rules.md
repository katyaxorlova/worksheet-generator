# Worksheet rules

DRAFT. The tutor will review and refine it. `CLAUDE.md` takes precedence if they conflict.

## 1. Before writing

1. Fix the **grade** (11 or 12), **course** (A or B), **topic** and **level**
   (slenkstinis / patenkinamas / pagrindinis / aukštesnysis, or a mix).
2. List the skill IDs from `taxonomy/skills.csv` that the worksheet covers. Use only rows
   with a matching grade, and course (B rows for B; A and B rows for A). Use status `ok`.
3. Find matching problems in `problem-bank/problems.csv` (by `skill_ids`, `course`,
   `achievement_level`). Each new problem is modelled on at least one of them.
   Prefer `programme = new` sources. Use `old` ones only for problem types that still fit
   the current programme.

## 2. Problems

- **Variation, not copying.** Change numbers, context and wording. Keep the problem type,
  the skills tested and roughly the same difficulty.
- **Order from easier to harder.** Group by level: slenkstinis → patenkinamas →
  pagrindinis → aukštesnysis. A heading can mark each group.
- **Formats** follow the exam:
  - `trumpasis_atsakymas`: one answer only, no working required. Give an answer line.
  - `isplestinis_sprendimas`: full solution required. Leave room to write it.
    Points are shown next to the problem.
- **Clean numbers.** Answers should be integers, simple fractions, short decimals or
  simple surds/logs, unless the exam problem type itself needs otherwise.
- **One meaning only.** State domains, units, rounding ("Atsakymą suapvalinkite iki
  dešimtųjų") and what form the answer takes.
- Realistic contexts (prices, distances, data) with plausible numbers, in a Lithuanian
  setting where natural (eurai, Lithuanian place names).
- Put the source problem in a comment after each problem:
  `<!-- šaltinis: <problem_id>; įgūdžiai: <skill_ids> -->`.

## 3. Language and notation

- Lithuanian throughout. Imperative plural as in the exams: *Apskaičiuokite*,
  *Išspręskite lygtį*, *Įrodykite*, *Raskite*, *Nubraižykite*.
- Decimal comma (`$3{,}5$`), `\operatorname{tg}`, `\lg`, intervals `$[a;\, b]$`.
- Maths in LaTeX: `$...$` inline, `$$...$$` display.

## 4. Answer key (atsakymai ir vertinimas)

- On a **separate page** after the problems (page break, see template).
- For each problem: the final answer, and for extended-solution problems a step table in
  the style of NŠA marking instructions:

  | Sprendimo žingsnis | Taškai |
  |---|---|
  | Teisingai sudaryta lygtis | 1 |
  | Teisingai išspręsta lygtis | 1 |
  | Užrašytas atsakymas | 1 |

- The step points add up to the problem's total.
- Where reasonable, note accepted alternative methods or answer forms.

## 5. Verification (required before a worksheet is finished)

1. Write a Python + sympy script that recomputes every answer independently from the
   problem statement (not by copying the answer key).
2. Save it as `worksheets/<worksheet-name>.check.py`. Run it and confirm every answer matches.
3. If an answer is not clean, ambiguous, or doesn't match: fix the problem or drop it,
   then re-run.
4. Re-check scope: every problem's skills belong to the chosen grade and course.

## 6. File naming

`worksheets/<grade><course>-<topic-slug>-<level>-<YYYY-MM-DD>.md`,
e.g. `worksheets/11B-tiesine-funkcija-patenkinamas-2026-11-20.md`.
