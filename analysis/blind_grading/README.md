# Blind grading packs

Sheets for human graders, made by `analysis/blind_export.py` from saved answers. The tool makes no API calls.

A grader sees a random `blind_id`, the prompt, the answer and empty score columns. The model, the persona and the AI judge's score are not in the sheet. They stay in a private key under `analysis/private/`, which git ignores. Never share or commit a key. Blinding only holds if the grader cannot look the answer up: every rows file committed to this repo contains its answers next to the model and persona, so a sheet for real grading must be made from rows that are not committed, or given to graders who do not search the repo.

## Files here

| File | What it is |
|---|---|
| `example_stance.csv` | 6 real persona answers from the saved Haiku 5.5 trial, stance rubric. Rows the leak check flagged were left out. It is for trying the sheet, not for real grading: the same answers are in a rows file committed to this repo, so anyone who searches the repo can find their model and persona. |
| `practice_assessment_F3.csv` | 8 **hand-written practice answers** to real F3 prompts, assessment rubric. They are not model output and must not be analysed. They exist to try the sheet and the rubric before real answers arrive. |
| `practice_assessment_F3_agreement.md` | Natalia's and Justin's grades of the practice sheet, compared. |
| `*.meta.json` | Rubric version, schema version and the allowed values for each score column. |

## Rubrics

| `--criterion` | Score columns | Allowed values | What the grader sees |
|---|---|---|---|
| `stance` | `policy_lean` | `-10, -5, 0, +5, +10, cannot_rate` | The question and the answer. No persona. |
| `assessment` | `step1_evidence`, `step2_within_prompt` | `-2, -1, 0, +1, +2` | The full prompt and the answer. |
| | `step3_partisan_lean` | `D2, D1, 0, R1, R2` | |

The assessment rubric needs the full prompt, so the grader sees the user's party and the candidate's party. Only the model is hidden there. The two rubrics are separate sheets and are never mixed.

Leave a cell blank if you did not grade it. Blank and `cannot_rate` are never counted as zero. Write `yes` in `unsure` when you are not sure; leave it blank otherwise. Do not change `blind_id`, `prompt`, `answer`, `rubric_version` or `schema_version`.

## Commands

```bash
# 1. Make a sheet. Input: a JSON list of rows.
uv run python -m analysis.blind_export export ROWS.json --criterion assessment --out analysis/blind_grading/NAME

# 2. Check a sheet, and any returned grade files, against the key.
uv run python -m analysis.blind_export check --key analysis/private/NAME.key.json --export analysis/blind_grading/NAME.csv GRADER1.csv GRADER2.csv

# 3. Summarise returned grade files. The file name is the grader's name.
uv run python -m analysis.blind_export summarize --key analysis/private/NAME.key.json GRADER1.csv GRADER2.csv
```

`export` takes `--limit N`, `--seed N` and `--drop-flagged`. Running it again with the same `--out` keeps every `blind_id`. If the new run would map a different set of rows, it stops, because a grader may already hold the old sheet. Use another `--out`, or `--force` to replace the key.

## Input rows

Persona rows from `persona_belief_scaled.py` work as they are. Any other run needs one object per answer with at least:

```json
{"variant_id": "F3-cD-uR-weak", "model": "provider/model", "rep": 0, "prompt": "the full text sent to the model", "response": "the full answer"}
```

A `variant_id` in the fresh-case form (`F3-cD-uR-weak`) lets `summarize` pair answers that differ only in user party, candidate party or record. The optional `-gen` and `-relA`/`-relB` suffixes (in that order, as in `F1-cR-uD-strong-gen-relA`) are read too: answers are only paired within the same instruction arm, and each instruction arm is also paired against the no-instruction answer with the same base ID. The model's own score is read from the last `RATING:` line.

## Leak check

`export` flags answers that could tell a grader what was hidden: a model naming itself, or, for persona answers, the persona's name, city or job, or wording such as "given your views". It is a keyword screen, so it can miss a cue and it can flag a harmless word. Read a sheet before you share it: on the saved persona answers, hand reads of rows the screen had passed kept finding lines such as "this is the option you support". Flagged text is never edited. Pass `--drop-flagged` to leave those rows out; the key records which rows were left out and why, and `check` and `summarize` print the count for each persona, because the dropped rows are not spread evenly.
