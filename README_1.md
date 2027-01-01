# Manuscript consistency check

A Claude skill that audits a scientific manuscript before submission. It checks the paper against itself, against the analysis code, and against its own reference list, and returns a Word file with tracked changes and comments, an Excel issue log, or both.

This repository contains the skill, a worked example (a simulated manuscript with its code, output and figures), the results of running the skill on that example, and the slides from a short talk about it.

## What the skill checks

| Check | What it looks for |
|---|---|
| Mechanical | Typos, spelling, grammar |
| Term consistency | Hyphenation, abbreviations, capitalization, notation, group labels |
| Substantive contradictions | Numbers, design facts, or conclusions that differ between abstract, methods, results, discussion, tables and figure captions |
| Methods versus code | Whether the SAS or R code does what the methods section says (cohort construction, model options, covariates, variance estimation, sensitivity analyses) |
| Code problems | Errors inside the code itself, such as inconsistent event coding or an unseeded bootstrap |
| Reference existence | Whether each reference is a real, findable publication with correct metadata, and not retracted |
| Claim-reference support | Whether each cited source supports the sentence that cites it |
| Small-cell suppression | Counts in tables, figures or text that a small-cell rule restricts (e.g., 1–10 for CMS data), including counts that can be derived by subtraction or from a percentage. Run only when a rule applies |
| Supplementary table citations | Whether every supplementary table is cited in the main text, and every citation points to the right table with the right label |

Reported numbers are checked against output only when exported tables or logs are supplied.

Out of scope by design: writing quality, whether causal language is justified, and whether a cited paper's own findings are correct.

## How it reports

- **Severity.** Every finding is Critical, Moderate or Minor. Methods-code mismatches, substantive contradictions, references that cannot be found, claims contradicted by their source, and small-cell violations are Critical.
- **Word file** (`<name>_checked.docx`). Tracked changes for typos, grammar and term fixes; comments for everything that needs the author's judgment, each starting with its severity and type and citing the code file and line.
- **Excel file** (`<name>_issues.xlsx`). An issue log sorted by severity and manuscript order, plus two reference tabs:
  - `References`: one row per reference with its existence verdict, the retrieved DOI or PMID, metadata differences, and a `PDF needed` flag.
  - `Reference claims`: one row per claim-reference pair with a verdict (Supported, Partially supported, Not supported, Contradicted, Could not assess), the evidence level (abstract or full text), and the source passage.

### Two rounds for references

The first round works from what can be retrieved online. Abstracts settle most general claims; specific claims often need the full text. Where the full text can't be reached, the claim is marked Could not assess and the reference is flagged `PDF needed`, with a suggested file name.

For the second round, put those PDFs in one folder and return with the folder and the Excel file. The skill re-assesses only the open claims and writes `_round2` copies of the outputs.

A reference verdict always rests on a retrieved record or passage, never on the model's recall.

## Repository layout


```
manuscript-consistency-check/      the skill
  SKILL.md
example/
  manuscript/
    Harlow_Vale_CS2_manuscript_v2.docx
  code/
    00_simulate_data.R             simulates the data; not part of the audited pipeline
    01_cohort.R
    02_descriptives.R
    03_models.R
    04_figures.R
    run_all.R
  output/
    analysis_log.txt
    table1_characteristics.csv
    table2_rates.csv
    table2_hazard_ratios.csv
    table3_sensitivity.csv
    cuminc_30y.csv
    risk_difference_30y.csv
  figures/
    figure1_cuminc.png
    figure2_forest.png
  results/
    Harlow_Vale_CS2_manuscript_v2_checked.docx
    Harlow_Vale_CS2_manuscript_v2_issues.xlsx
slides/
  <talk-title>.pptx
README.md
```

## The worked example

The example manuscript is a competing risks analysis of carbon disulfide exposure and ischemic heart disease mortality in a historical cohort of viscose rayon workers. **The plant, the cohort and all data are fictitious and were simulated** (`00_simulate_data.R`). The manuscript contains deliberate errors so there is something to find.

Running the skill on the manuscript, the four pipeline scripts, the log, the six exported tables and the two figures produced:

- **43 findings on the main issue log**: 17 Critical, 17 Moderate, 9 Minor.
- **Reference existence**: 6 of 8 references verified, 1 with the wrong journal, 1 not found.
- **Claim-reference support**: 17 claim-reference pairs assessed; 12 supported, 1 contradicted by its source, 4 that could not be assessed without the full text.

Examples of what it caught:

- The methods say models adjust for smoking; no model in `03_models.R` includes it.
- The text says at least 1 year of employment was required; the code uses 6 months.
- The text says 1,000 bootstrap resamples and the Efron method for ties; the code uses 500 and Breslow.
- The latency analysis is described as excluding the first 10 years; the code excludes 5.
- The Fine-Gray model censors deaths of unknown cause, while the primary analysis counts them as competing events.
- The results report a global proportional hazards test of P = 0.30; the log shows 0.030.
- A hazard ratio of 1.88 appears as 1.68 in one table and as "68% higher" in the discussion.
- The Figure 1 caption says Kaplan-Meier; the figure is drawn from the Aalen-Johansen fit.
- One reference could not be found in any index, and another is cited for the opposite of what its abstract concludes.

The full list is in `results/`.

## Using the skill

1. Add the `manuscript-consistency-check` folder to Claude as a skill.
2. Start a conversation and attach the manuscript (`.docx`), any supplementary files, the analysis code (`.R`, `.Rmd`, `.qmd`, `.sas`), and any exported tables, logs or figures.
3. Ask Claude to run the manuscript consistency check.
4. Answer three questions: which output you want (Word, Excel or both), the scope of the claim-reference check (all cited claims, specific claims only, or skip), and whether a small-cell suppression rule applies to the tables and, if so, what it is.

To reproduce the example, attach everything under `example/` except `results/` and compare what you get with the files in `results/`. Output will vary somewhat from run to run.

### Requirements

- The reference checks need web search or a connected literature tool. Without one, the skill skips them and says so.
- The skill reads code; it does not run it. Regenerating the example output requires R with the `survival` package (the supplied log is from R 4.3.3, survival 3.5-8).

## Suggesting changes

`SKILL.txt` is a plain-text copy of the skill's instructions (the `SKILL.md` inside `manuscript-consistency-check.skill`, which is a zip archive). To suggest a change, edit `SKILL.txt` and open a pull request or an issue. The `.skill` file is rebuilt from it.

## Limitations

- Findings are a prompt for the author's judgment, not a verdict. Check each one against the source before acting on it.
- An abstract-level verdict on a cited claim is weaker than a full-text one, and is labelled as such.
- "Not found" is not proof that a reference is fabricated: books, reports, theses and older or non-English papers are often unindexed.
- The skill does not re-run the analysis, so it cannot say how much an estimate would change once a code problem is fixed.

## Slides

`slides/` contains the deck from an informal talk introducing the skill, using the worked example above.

## Author

Nina Joyce, PhD, Brown University School of Public Health


