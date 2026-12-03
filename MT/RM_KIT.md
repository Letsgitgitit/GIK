# ISDA / CSA Master Tracker – extraction kit

| File | What it is |
|---|---|
| `ISDA_CSA_Master_Tracker_TEMPLATE.xlsx` | Blank tracker. Its **Dictionary** and **Lists** sheets drive everything below. |
| `EXTRACTION_RULES.md` | Rules the model follows (embedded automatically in every prompt). |
| `make_prompt.py` | Builds the paste-ready prompt (rules + JSON skeleton) for one agreement and sub-type. |
| `load_terms.py` | Validates the model's output and loads it into the tracker. |
| `tracker_common.py` | Shared helper (must sit next to the two scripts). |
| `prompt_HF.txt`, `prompt_SP-FUND.txt`, `prompt_SP-PORTCO.txt` | Pre-generated prompts (Agreement_ID placeholder `NEW-ISDA-YYYY` – replace it). |
| `OPUS_XLSX_ROUTE.md` | Follow-up prompt for the "model writes the .xlsx" route. |

Needs Python 3.8+ and `openpyxl`. No other packages.

## Once
1. Copy the template to your working tracker, e.g. `ISDA_CSA_Master_Tracker.xlsx`. Keep the blank template untouched.
2. Field changes (add / drop a field, change a list, change a sub-type tier) are made in the tracker's **Dictionary** / **Lists** sheets. Prompts and validation follow automatically. Keep Field_IDs stable once data is loaded.

## Per agreement
1. **Collate the pack into one PDF** in this order: master agreement + Schedule → CSA → amendments (oldest first) → side letters / hedging letter / facility or intercreditor extracts (PortCo). Before each document insert a one-line page:
   `=== DOC 2 · VM CSA · 24-Oct-2025 ===`
   (Word: a page with that line, then print to PDF; Acrobat: insert blank page + text.)
2. **Make the prompt**
   `python make_prompt.py --template ISDA_CSA_Master_Tracker.xlsx --id abc-ISDA-2024 --subtype HF`
   Sub-types: HF, SP-FUND, SP-PORTCO, FI-BANK, FI-INS, FI-AM, CORP.
   If answers get cut off, use `--part 1` then `--part 2` (two chats or two turns) and load both files together.
3. **Run it**: upload the PDF, paste the prompt. If the answer ends with `<<<CONTINUES …>>>`, reply `continue` and save each JSON block as its own file.
4. **Validate first**
   `python load_terms.py --workbook ISDA_CSA_Master_Tracker.xlsx out.json [out_part2.json] --dry-run`
   Read `review_<ID>_<time>.csv`: ERROR = row not loaded · WARN = format / list problem (with suggestion) · REVIEW = needs a human (Not found, Illegible, Low confidence, missing fields, no source) · INFO = numeric value without excerpt.
5. **Load**
   `python load_terms.py --workbook ISDA_CSA_Master_Tracker.xlsx out.json [--apply-safe-fixes]`
   A timestamped backup is written first. `--apply-safe-fixes` converts only unambiguous formatting ("250,000" → 250000, "25%" → 0.25, wrong letter case on a list value, non-ISO dates). Everything it changed is listed as FIXED. Synonyms ("NY" → New York) are only suggested, never applied.
6. Open in Excel → **Validation** sheet → fix rows in **Terms** (filter the Check column) → add your own judgement to **Red Flags** (Source = Manual).
   Re-loading the same Agreement_ID replaces its Terms rows and its extraction red flags. Manual red flags and other agreements are untouched.

## Comparing the two routes (same pack)
- **Route A**: JSON → `load_terms.py`.
- **Route B**: same chat, paste `OPUS_XLSX_ROUTE.md` → download the .xlsx → `load_terms.py ... file.xlsx --dry-run`.
- Compare the two review CSVs (ERROR / WARN counts), then spot-check 10 values against the PDF (amounts, NAV %, day counts, MTA / threshold, close-out method).
- Expect route B to add transcription risk (re-typing, number formatting) without adding information. Its value is as a quick visual before Python is available.

## Good habits
- One agreement per chat (fresh context = fewer cross-contamination errors).
- Agreement_ID convention: `<lowercase initials>-<master>-<year>`, e.g. `abc-ISDA-2024`, `abc-FBF-2019`.
- Never put individuals' names, account numbers or emails in the tracker. The rules tell the model this, and the loader warns on emails and long digit runs.
