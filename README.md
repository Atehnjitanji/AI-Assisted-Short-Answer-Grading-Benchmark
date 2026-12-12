# AI-Assisted Short-Answer Grading Benchmark

BA808 Team 6 at Boston University Questrom School of Business

This project evaluates how closely Gemini grades short-answer quizzes compared with a team-labeled answer key. The benchmark tests whether a reference answer improves grading, how performance changes on an open-ended SQL question, and when the grader should defer to an instructor. n8n runs the experiment, Google Sheets stores the cases and results, and Google Cloud Vertex AI serves the model.

## Project files

| File | What's inside |
| --- | --- |
| [n8n workflow](BA808%20-%20Short%20Answer%20Grading%20%281%29.json) | Importable workflow for running and logging the benchmark |
| [Golden dataset and results workbook](BA808%20Grading%20Benchmark%20-%20Golden%20Dataset%20%281%29.xlsx) | Gold cases, execution logs, formulas, and charts |
| [Team memo](BA808%20Team%206%20-%20Memo.docx) | Project rationale, error analysis, and recommendations |

## Dataset and experiment

The quiz workbook contains 40 sample answers across five questions. The original and standardized quiz runs each used the same 32 case IDs across the first four questions, with eight responses per question. The benchmark includes full credit (2), partial credit (1), zero credit (0), and escalation for human review. A separate SQL JOIN stress test reused eight case IDs across three difficulty levels. The workbook preserves the answer text for Difficulty 3 and the result logs for all three levels.

Each case includes the question, student response, rubric, a reference answer, and the team's expected action and score. The exported workflow supports two prompt configurations.

| Configuration | What Gemini receives |
| --- | --- |
| `rubric` | Question, student answer, and rubric |
| `rubric_reference` | The same inputs plus a reference answer |

The workflow keeps the team's expected action and score for evaluation after Gemini responds. The reference answer is a sample response. The gold score and action are the expected decisions for the specific student answer.

## How the workflow works

1. **Run settings** selects the spreadsheet, model, location, cases, prompt configurations, and token rates.
2. **Read golden dataset** loads the cases. **Prepare cases** validates the selected rows and creates one job per case and prompt.
3. **Loop over cases** runs the jobs. **Build grading request** assembles the prompt and **Grade with Gemini** calls Vertex AI. Gemini returns an action, two binary rubric scores, and a short explanation. On escalation, both rubric scores are null.
4. **Score and time decision** adds the rubric points for a grade, checks the model decision against the gold label, and records latency, token counts, and estimated cost.
5. **Write results_log** appends one row per job and returns to the loop. Once the jobs are exhausted, the loop routes to **Finished**.

Agreement requires the correct action and, for graded cases, the exact total score. Escalation recall is the share of cases labeled for human review that the model actually flagged. The workbook also summarizes median latency and estimates cost from input and output tokens multiplied by their respective rates.

## Benchmark results

The figures below come from the workbook's **Calculations** tab and use agreement counts for each prompt configuration.

| Trial | Rubric only | Rubric + reference |
| --- | ---: | ---: |
| Original quiz | 24/32 (75.0%) | 23/32 (71.9%) |
| Standardized quiz | 32/32 (100%) | 31/32 (96.9%) |
| SQL JOIN Difficulty 1 | 8/8 (100%) | 7/8 (87.5%) |
| SQL JOIN Difficulty 2 | 7/8 (87.5%) | 7/8 (87.5%) |
| SQL JOIN Difficulty 3 | 4/8 (50.0%) | 4/8 (50.0%) |

- On the standardized quiz, rubric only caught **8 of 8** expected escalations. Adding the reference answer caught **7 of 8**.
- The Difficulty 3 repeat and the second model both matched **4 of 8** decisions per prompt and missed **both** expected escalations. The second model had higher estimated token costs on those cases.
- Rubrics, question wording, and some answers changed between the original and standardized quizzes. The improvement describes the two tested versions. The small, curated dataset limits how far these results generalize to live grading.

## Run the benchmark

1. Import the workflow JSON into n8n and convert the workbook to a native Google Sheet.
2. Copy **Gold - Standardized quiz** to a tab named `golden_dataset`. For the 32-case standardized trial, keep cases `C01` through `C32` in that input tab. To try the hardest SQL test, use **Gold - JOIN difficulty 3** as the source instead.
3. Create a blank `results_log` tab and copy the header row from **Results - Standardized quiz**. Use the header row only so new runs append to an empty log.
4. Set up a Google service account credential in n8n. Give the service account edit access to the Google Sheet and permission to invoke Vertex AI in your Google Cloud project. Enable the Google Sheets and Vertex AI APIs and select your credential in **Read golden dataset**, **Grade with Gemini**, and **Write results_log**. [n8n Google service account setup](https://docs.n8n.io/integrations/builtin/credentials/google/service-account/)
5. In **Run settings**, replace `spreadsheet_id` and `project_id`, set `model_id` and `location` to a supported model and location in your project, and set the input and output token rates for that model. The defaults in the export reflect the benchmark configuration.
6. Set `case_filter` to `C01` for the standardized quiz or `C33` for the SQL JOIN test. Run the workflow manually. With both configurations enabled, check that `results_log` has two new rows. Set `case_filter` to `ALL` to run the selected dataset.

The original-quiz dataset tab is a historical snapshot. To rerun it, restore the human-labeled `gold_score` column for all grade cases before using it as input. Escalation cases require a blank `gold_score`.

Before publishing the workflow JSON, replace the original spreadsheet and cloud project IDs with placeholders and remove the exported credential references. Keep service account keys in n8n credentials. [n8n workflow export and import](https://docs.n8n.io/build/manage-workflows/export-and-import/)

## Team

Ateh Nji-Tanji, Chao-Tsun Hsu, Yimei (Emily) Zhao, and Muntira (View) Samalapa.
