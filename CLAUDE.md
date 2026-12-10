# CLAUDE.md — standing instructions for AI assistants in this repo

This project generates mathematics practice worksheets for Lithuanian students.
They follow the Lithuanian mathematics programme (Matematikos bendroji programa) and the
style of the national exams (VBE A and B courses, later PUPP).

## Language and notation

- Worksheets, problems and answer keys are written in **Lithuanian**.
- Use Lithuanian notation:
  - decimal comma: `3,5`, not `3.5` (in LaTeX write `3{,}5` so no space appears after the comma)
  - `tg`, `ctg`, not `tan`, `cot` (LaTeX: `\operatorname{tg} x`)
  - `lg` for log base 10, `ln` for the natural log, `\log_a` otherwise
  - intervals written `[a; b]`, `(a; b)`, `[a; +\infty)`, with a semicolon separator
  - standard Lithuanian textbook terminology
- Maths is written in LaTeX: `$...$` inline, `$$...$$` for display.

## Content scope

- Only use topics and skills that appear in `curriculum/` (and `taxonomy/skills.csv`)
  for the chosen grade and course. Never add content from outside the programme.
- The A course includes all B content. B worksheets must **never** include A-only topics.
- Skills with status `patikrinti` are unverified. Do not rely on them unless the user
  confirms them.
- New problems must be **variations** of real exam problem types from `problem-bank/`,
  not copies. Change the numbers, context and wording. Keep the type, difficulty and
  skills being tested.

## Answer checking

- Every answer in an answer key must be checked by actually computing it with a script
  (Python + sympy) before the worksheet counts as finished. Put check scripts in
  `scripts/`, or next to the worksheet in `worksheets/`.
- If a problem has no clean answer or is ambiguous, fix it or drop it.
- Answer keys follow the style of NŠA marking instructions (vertinimo instrukcijos):
  final answer plus points per step.

## Files

- **Never edit files in `sources/`.** They are raw official downloads.
- Keep the curriculum files' content exactly as written. Only fix broken Markdown.
  Keep every "(patikrinti)" marker.
- How to write worksheets: `rulebook/worksheet-rules.md`. Layout: `templates/worksheet-template.md`.

## Software

- Ask the user before installing any software or packages.
