# lt-math-worksheets

Practice worksheets for Lithuanian upper-secondary maths students (11–12 klasė, A and B
courses, PUPP later). They follow the *Matematikos bendroji programa* and the style
of the NŠA national exams (VBE).

## How it works

1. **Curriculum**: `curriculum/` holds one Markdown file per grade and course
   (11-B, 11-A, 12-B, 12-A) with the programme content. Items marked "(patikrinti)" are
   not yet verified.
2. **Skills map**: `taxonomy/skills.csv` breaks the curriculum into content statements
   with IDs like `11B-SS-03` (areas: SS, MS, GM, DT).
3. **Problem bank**: `problem-bank/problems.csv` tags past exam problems by skill, level,
   points and solve rate. Full texts and solutions go in `problem-bank/texts/`.
4. **Sources**: `sources/` holds the official PDFs (programme, exams, marking
   instructions, matrices and statistics). These files are never edited.
5. **Generation**: worksheets are written by following `rulebook/worksheet-rules.md` and
   `templates/worksheet-template.md`. Every answer is checked with a Python + sympy script.
   Output goes to `worksheets/`.

`CLAUDE.md` holds the standing rules for any AI assistant working in this repo.

## Asking for a worksheet

State the grade, course, topic and level, for example:

> Make a worksheet for 11 B, topic "Tiesinė funkcija", patenkinamas–pagrindinis level,
> 8 problems.

## Folder overview

| Folder | Contents |
|---|---|
| `curriculum/` | Programme content per grade/course |
| `sources/` | Raw official files (read-only) |
| `taxonomy/` | Skills map |
| `problem-bank/` | Tagged past exam problems |
| `rulebook/` | Rules for writing worksheets |
| `templates/` | Worksheet layout |
| `worksheets/` | Generated worksheets and their check scripts |
| `scripts/` | Helper scripts (answer checking, PDF export) |
