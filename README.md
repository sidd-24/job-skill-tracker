# Job Market Skill Tracker

![tests](https://github.com/sidd-24/job-skill-tracker/actions/workflows/tests.yml/badge.svg)
![collect](https://github.com/sidd-24/job-skill-tracker/actions/workflows/collect.yml/badge.svg)

Which skills do employers in Germany ask for, and does that change over time? A daily pipeline collects job postings, extracts the skills, seniority and language requirements from each one, and keeps a growing history. The results below are regenerated automatically after every run.

## Results

<!-- RESULTS:START -->
*10,259 postings in Germany, published 2026-11-03 to 2026-12-24. Updated automatically.*

![Top skills](docs/top_skills.png)

- **1,633 postings** are for working students, interns, thesis students or juniors.
- **43% of postings are written in English**, and 25% of those still ask for fluent German (vs 54% of German-language postings).

| Role family | Postings | Fluent German asked | Written in English | Most mentioned skills |
|---|---:|---:|---:|---|
| sales & marketing | 1,378 | 54% | 32% | MS Office (9%), Excel (8%), LLM / GenAI (5%), SAP (2%), Agile / Scrum (2%) |
| software engineering | 1,223 | 27% | 63% | Python (35%), CI/CD (34%), TypeScript (25%), SQL (23%), AWS (23%) |
| ML & AI | 782 | 37% | 55% | LLM / GenAI (46%), Python (41%), Machine learning (28%), SQL (19%), TypeScript (14%) |
| other engineering | 658 | 25% | 67% | Python (27%), Agile / Scrum (15%), C++ (11%), Linux (11%), LLM / GenAI (8%) |
| product & project management | 528 | 42% | 36% | MS Office (13%), Agile / Scrum (10%), Jira (9%), LLM / GenAI (7%), Excel (6%) |
| data & analytics | 475 | 33% | 54% | SQL (47%), Python (45%), Machine learning (20%), ETL (19%), Excel (15%) |
| IT operations & support | 146 | 39% | 12% | MS Office (46%), Linux (25%), Azure (15%), SQL (7%), Python (7%) |

Role families with fewer than 25 postings are left out of the table.

![Weekly trend](docs/trend.png)
<!-- RESULTS:END -->

## How it works

```mermaid
flowchart LR
    A[Arbeitnow job board API] -->|daily, polite paging| B[collect.py<br/>new postings in Germany]
    B --> C[data/*.parquet<br/>raw fields + description text]
    C --> D[skills.annotate<br/>skills, level, role, language]
    D --> E[report.py<br/>charts, summary.json, README]
```

1. **Collect.** [`collect.py`](collect.py) reads the latest postings from the [Arbeitnow API](https://www.arbeitnow.com/blog/job-board-api), a free, public job board API covering Europe.
   - It reads ten pages at most, spaced six seconds apart, and waits when the API answers "too many requests".
   - It keeps postings located in Germany and skips the ones already stored.
   - Each posting is stored with the date it was first seen, so the data becomes a history.
   - Every run writes its own small file. Until December 2026 one growing file was committed in full every day, which added about 400 MB to the repository in seven weeks.
2. **Store raw, derive later.** The cleaned description text is stored, and skills are not. Skills, seniority level, role family and posting language are recomputed from the text on every report. When a rule is improved, it applies to the whole history, not just to new postings.
3. **Extract.** [`skills.py`](skills.py) uses about 50 skill patterns (programming, data and BI tools, ML and GenAI, cloud, ways of working, language requirements) plus rules for seniority and role family. They are rules, not a model, so every match can be explained and is covered by tests.
4. **Report.** A job that the same company posts again for the same place counts once. [`report.py`](report.py) writes the charts, [`results/summary.json`](results/summary.json) and the results section of this README. A weekly trend chart appears once four weeks of data have been collected.
5. **Schedule.** A [GitHub Actions workflow](.github/workflows/collect.yml) runs every morning: it collects, reports, and commits the new data.

### A bug worth mentioning

The first version found "ETL" in 23 % of all postings, including sales roles. The reason: each pattern was wrapped in word boundaries as `(?<!\w)etl|elt(?!\w)`. Without a group, the boundaries applied only to the first and last alternative, so "elt" matched inside "gezielte" and "weltweit", and "rag" (as in RAG) inside "Auftrag". With the group, `(?<!\w)(?:etl|elt)(?!\w)`, the share fell to a plausible level. The tests now include these words.

A second fix went the other way. The German-language pattern ended at "deutsch", so the most common phrasing, "sehr gute Deutschkenntnisse", didn't match. After the fix, the share of German-language postings asking for fluent German went from 19 % to 38 %. Since skills are derived from the stored text, the correction applied to every posting already collected.

A third fix came from reading what the rules missed in 11,457 collected postings. "Deutschkenntnisse auf C1-Niveau" and "fluency in English and German" didn't count as a requirement, "you excel at" counted as Excel, and a propulsion engineer counted as a software engineer. With the new rules, and repeated posts counted once, 25% of English-language postings ask for fluent German instead of 13%, and 54% of German-language postings instead of 44%.

## Running it

```bash
git clone --depth 1 https://github.com/sidd-24/job-skill-tracker   # without the 400 MB of old data copies
cd job-skill-tracker
python -m venv .venv
.venv\Scripts\activate             # source .venv/bin/activate on Mac/Linux
pip install -r requirements.txt

python collect.py                  # about a minute
python report.py
pytest
```

## Project structure

```
collect.py            API paging, rate-limit handling, Germany filter, incremental store
skills.py             skill patterns, seniority, role family, language, Germany filter
report.py             charts, summary.json, README results section
data/                 the collected history, one parquet file per run
tests/                extraction rules, including the regressions above
```

## Limitations

- **One job board.** Arbeitnow lists roughly 1,400 new German postings a week, with many startups and international companies. It isn't a sample of the whole German job market, which is why English-language postings are frequent.
- **Rules, not measured accuracy.** The rules were checked by reading samples of matches. There is no hand-labelled test set, so precision and recall are not known.
- **Mentions, not requirements.** A skill counts if the posting mentions it, whether it's required or "nice to have".
- **Location is free text.** It is matched against a list of about 110 places and "Germany". Postings listed only as "Remote", without a location, or only with a small town are left out.
