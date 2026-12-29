# CareMatch

**Find the right care in India, and know why to trust the answer.**

**[Watch the demo (2.5 min)](https://drive.google.com/file/d/10Rhk7EOS42YudWVIZFz0DcujLDztApqp/view)** · CMU × Databricks Datathon, Fall 2026

- **Every suggestion quotes its evidence.** On the golden set, 249 of 249 quotes are found word for
  word in the facility record.
- **Rules, not an LLM.** The patient ranking trains no model and uses no LLM to score or explain:
  the rules fit on one page, give the same answer every time, and cannot invent a citation.
- **Near and credible, not just near.** It takes the nearest distance band (25 / 75 / 150 / 300 km)
  that contains any credible facility; inside it, stronger evidence first.
- **It says when it does not know.** When the records do not support a recommendation, CareMatch
  says so instead of padding the list.

![CareMatch on one page: a service and a place, post office PIN codes and facility records go in; rules grade the evidence, rank by distance band and check every quote before the Find care app shows up to three facilities; for planners, a lead model and access gaps feed the planner pages](docs/overview.svg)

A community health worker has a patient who needs dialysis, an emergency caesarean or a newborn ICU. CareMatch takes a
**service** and a **place** (city, district, 6-digit PIN code or coordinates) and returns up to three facilities from the
Virtue Foundation dataset of 10,088 Indian facilities. Every suggestion quotes the facility text it rests on, says how
strong that evidence is and how far away the facility is, lists what is still uncertain, and gives the questions to ask
by phone. When the records do not support a recommendation, CareMatch says so instead of padding the list.

For planners it answers the next questions: **which districts are far from any facility with credible evidence, do
those districts also show high need, and if we can only make ten phone calls this week, whom should we call first?**

Built for the CMU × Databricks Datathon (Fall 2026) on Databricks Free Edition.

| Deliverable | Where |
| --- | --- |
| Single-file notebook (code, analysis, results) | [`CareMatch.ipynb`](CareMatch.ipynb): run all on Databricks or locally |
| Demo video (2.5 min) | [Team CareMatch.mp4](https://drive.google.com/file/d/10Rhk7EOS42YudWVIZFz0DcujLDztApqp/view) |
| App for health workers | Databricks App (Streamlit) in [`app/`](app/), deployed on Free Edition; see [`docs/deploy.md`](docs/deploy.md) |
| How it works | [`docs/system_design.md`](docs/system_design.md), [`docs/design.md`](docs/design.md), [`docs/evidence_calibration.md`](docs/evidence_calibration.md), [`docs/sort_modes_contract.md`](docs/sort_modes_contract.md) |
| Does it work | [`docs/evaluation.md`](docs/evaluation.md) |
| Actionable insights for planners | [`docs/impact.md`](docs/impact.md), [`docs/call_plan.md`](docs/call_plan.md), [`docs/lead_model.md`](docs/lead_model.md) |

## Why this is hard

The records were extracted automatically from web pages, so every field is a claim, not a fact:

- **A claim is not a service.** "MRI facility (outsourced)", "Caesarean section facility not available on-site" and a
  department list that happens to mention nephrology all contain the right words.
- **Locations contradict each other.** 434 records have coordinates that disagree with both their PIN code and their city.
- **Some records merge two facilities.** 12% of records contain statements about another branch or city.
- **Coverage is uneven.** 88% of facilities are private and 5% public; rural districts are thinly covered.

So a keyword search is wrong most of the time. 5,155 records match C-section keywords, but only 9% carry a claim that the
operation is performed; from 93% of India's PIN areas the nearest keyword match is one of the other 91%, and a facility
with a credible claim is a median 26 km farther.

![Keyword matches against credible claims, by service](docs/img/keyword_vs_claim.png)

## How CareMatch decides

1. **Read each claim on its own.** Every item of the `procedure`, `equipment` and `capability` lists (and each
   description sentence) is classified as *direct*, *listed* (inside a department list), *indirect* (referral,
   outsourced, planned), *negative*, *mention* or *related* (a department, not the service).
2. **Turn claims into an evidence tier** per facility and service: **Strong** (two or more distinct direct claims in
   different columns, or with a related department), **Moderate** (one direct or listed claim), **Weak** (only indirect,
   passing or related evidence). Dentists, pharmacies and single-doctor listings are capped at Weak; small clinics
   claiming inpatient services and contradicted claims at Moderate. Only Strong and Moderate are ever recommended.
3. **Judge each location** by comparing the record's coordinates, its PIN code centre and its city centre. When two
   agree and one does not, the odd one out is treated as the error; unresolved conflicts lower the tier.
4. **Rank by distance bands, then evidence.** Take the nearest band (25 / 75 / 150 / 300 km) that contains any
   credible facility; inside it, stronger evidence first, then shorter straight-line distance. If only Moderate options
   are near and a Strong one is in the next band, show it as "farther, but stronger evidence". If nothing credible is
   within 300 km, say so.
5. **Explain and check every answer.** Each card cites quotes with their column, states what the evidence can and
   cannot show (a C-section record does not prove a surgeon is on duty tonight), lists uncertainties, and suggests the
   next step. Eight automatic checks run on every answer, including **citation fidelity**: every quote must appear word
   for word in the facility record.

The patient ranking trains no model and uses no LLM to score or explain: the rules fit on one page, give the same
answer every time, and cannot invent a citation. We chose distance bands over a weighted score because a single number
hides the trade-off between "near" and "well evidenced"; bands make it explicit.

**Why not always the closest, or always the best?** Always sending a patient to the closest facility is actionable but
not impactful: it ignores whether that facility can actually provide the service. Always sending them to the best
documented facility is impactful but often not actionable: it may be too far or unaffordable. CareMatch's default
balances the two: credible evidence within the nearest reachable radius, with options for urgency, cost and price. (A separate statistical model, below,
only suggests which facilities planners should phone to verify; it never changes what a patient is shown.)

## System architecture

The drawing at the top is the short version; this one shows every part.

![CareMatch system architecture: three sources, an in-memory index, the ranking and planner logic, and the pages they feed](docs/architecture.svg)

Three sources are loaded into one in-memory index. On the patient path the evidence is graded, facilities are ranked
by distance band and every quote is reviewed before the Find care app shows it. The planner path reads the same index,
but its pages show snapshots committed under `analysis/` (dashed). The survey data and the lead model stay on the
planner side and never reach the patient ranking.

## The app

<table>
  <tr>
    <td width="50%"><a href="docs/screenshots/01_find_care_home.png"><img src="docs/screenshots/01_find_care_home.png" alt="Find care: the landing page"></a></td>
    <td width="50%"><a href="docs/screenshots/04_did_you_mean.png"><img src="docs/screenshots/04_did_you_mean.png" alt="A misspelled place offers the place it probably meant"></a></td>
  </tr>
  <tr>
    <td valign="top"><a href="docs/screenshots/02_results_dialysis_delhi.png"><img src="docs/screenshots/02_results_dialysis_delhi.png" alt="Dialysis near Delhi: three cited options and the matching map pins"></a></td>
    <td valign="top"><a href="docs/screenshots/06_call_plan_low_caesarean.png"><img src="docs/screenshots/06_call_plan_low_caesarean.png" alt="Verification map: three calls aimed at districts where caesareans are rare"></a></td>
  </tr>
</table>

Top: the landing page, and a misspelled place offering the place it probably meant. Bottom: dialysis near Delhi with the
quoted evidence and matching map pins, and the planner's call plan aimed at districts where caesareans are rare.
All eight screenshots, with captions, are in [`docs/screenshots/`](docs/screenshots/).

- **Find care**: a search box, then a numbered list next to a map whose pins carry the same numbers. Three orders:
  **Best evidence** (the ranking above, with optional urgency and cost preferences), **Nearest** (straight-line, among
  credible branches whose location is certain), and **Compare listed prices** (within an extra distance you choose).
  Prices are shown exactly as quoted (exact, range, "up to", "from", free) with unit and conditions; quotes without a
  unit or with mismatched eligibility or inclusions are kept out of the comparison, insurer limits and equipment costs are labelled "not a patient price", and
  a public operator is never described as free. Prices are rarely documented, so this order usually falls back to
  distance and says so. A side-by-side note shows when the three orders pick different facilities.
- **Describe the situation** (optional): plain words such as "bleeding after delivery" or "road accident, head injury"
  (common English and romanized Hindi phrases; Hindi spellings unreviewed) suggest the service. The user chooses any travel preference. Danger
  signs show "call 108 / 102" first. Nothing is searched until the user checks the form and presses Find care; an
  ambiguous description only offers switches, and it is never a diagnosis.
- **Directions** open Google Maps (driving, driving that tries to avoid tolls, or walking) for reliably located
  branches only; the link carries the destination and nothing about the patient or where they are.
- **Planner pages**: a verification map (which PIN areas gain C-section coverage if the first 3, 5 or 10 calls succeed,
  counting every PIN area or only those in districts where caesareans are rare), service-verification leads with their
  model reasons and cited text, and travel-time scenarios under stated assumptions.
- **Forgiving input**: a misspelled place ("Banglore") offers the places it probably meant; "Patna Bihar", swapped
  coordinates and map-app formats ("25.6° N, 85.1° E") are understood.

## Results

On a golden set of 38 queries (nine services; metros, tier-2 cities, rural PIN codes, remote and northeast districts):

| Check | Result |
| --- | --- |
| All quality checks pass (8 per answer on this set; up to 10 when prices or sort orders apply) | 38 / 38 queries |
| Quotes found word for word in the source column | 249 / 249 |
| Duplicate facility in a top 3 | 0 |
| Honest "nothing credible within 300 km" | 2 (Port Blair) |
| Median distance to the top recommendation | 1–3 km in cities, ~115 km in rural and remote places |
| Same top-1 when distance bands change (20/60/120/250 or 30/90/180/350 km) | 95% / 97% |

Every top-1 quote was judged by two independent model reviewers; a team member adjudicated all disagreements plus a
random sample of agreements. No reviewer found a quote that contradicts the service.

**Planner view** (all three tables: facilities, India Post PIN directory, NFHS-5): documented C-section care is within
50 km of only 46% of India's post offices. 27 districts are both far from it and have an NFHS caesarean rate below 5%,
mostly in the northeast; 21 of them are partly data gaps (few listings of any kind), which is itself an actionable
insight: fix the data before building. NFHS-5 agrees with the direction of this measure: the median district caesarean
rate falls from 24% where documented care is within 25 km to 14% where it is over 100 km away (an association, not a cause).
Details and five actionable insights: [`docs/impact.md`](docs/impact.md).

![Distance to documented C-section care, and NFHS-5 caesarean rates by distance](docs/img/access_gap_map.png)

**Whom to call first.** For C-section within 50 km, 7,402 of 14,008 reliably located PIN areas already have a facility
with credible evidence. Choosing calls greedily (each one adds the most still-uncovered PINs) would add **365 PINs with 3
calls** if the facilities confirm the service, against 152 for the three candidates with the largest individual reach
(they overlap); if the first call fails, the next two still add 258. A separate positive-unlabeled model, trained without
any C-section or maternity wording and tested on whole regions it never saw, ranks proxy positives with ROC-AUC 0.839 /
PR-AUC 0.053 (base rate 0.0125) against 0.757 / 0.031 for a simple rule, which is better at the very top of the list.
Details: [`docs/call_plan.md`](docs/call_plan.md), [`docs/lead_model.md`](docs/lead_model.md).

**Then we checked where those calls go, and changed the objective.** They go to Kerala, Andhra Pradesh and Tamil Nadu:
districts with a median NFHS-5 caesarean rate of 48%, where one more documented facility changes little. Counting only
PIN areas in districts with a rate below 10% (1,142 PINs; 825 have no documented C-section care within 50 km), the
first calls go to Darbhanga Medical College (it would cover Samastipur, rate 6%), Katihar Medical College (4%) and Jyothi
Hospital in Mayurbhanj (9%). **Three calls reach 86 of those PIN areas and ten reach 205; the PIN-count plan reaches 0
and 20.** This is where the three tables meet in one decision: facility text decides who is a lead, the PIN directory
decides who gains coverage, and NFHS-5 decides whose coverage matters most.

![Call plans: overlap decides how much ten calls add; the objective decides who gains](docs/img/call_plans.png)

## Run it

**On Databricks Free Edition.** Import [`CareMatch.ipynb`](CareMatch.ipynb) and *Run all* on serverless compute; it reads
the three challenge tables from Unity Catalog through Spark (about 2–3 minutes on serverless). To deploy the app, follow
[`docs/deploy.md`](docs/deploy.md).

**Locally** (Python 3.10+, standard library only for the engine). Export the tables with
[`notebooks/00_export_data.py`](notebooks/00_export_data.py) into `data/`, then:

```bash
python -m unittest discover -s tests
```

```bash
python -m scripts.ask "dialysis|Patna" "C-section|Aurangabad, Bihar" "NICU|845401"
```

```bash
streamlit run app/Find_care.py
```

```bash
python -m scripts.run_eval
```

```bash
python -m scripts.access_gaps
```

```bash
python -m scripts.call_plan --service c_section --radius 50 --budget 10
```

```bash
python -m scripts.lead_model
```

```bash
python -m scripts.build_notebook --execute
```

The last command regenerates the single-file notebook from the package source, so the notebook, the app and the tests
always run the same code.

## Repository

```text
carematch/      engine: textutil, services, evidence, geo, price, decision, review, recommend, strategy_compare,
                render, datasource; planner tools: planner, calls, call_map, lead_model, travel_scenario
app/            Databricks App (Streamlit), UI only; app/pages/ for the planner pages
notebooks/      00_export_data (snapshot tables), 02_demo (widgets)
scripts/        evaluation, access-gap analysis, call plan, lead model, notebook builder, CLI
eval/           golden queries, results, review sheet, strategy comparisons
analysis/       district access gaps, priority lists, call plan, PIN coverage, verification leads
docs/           design, calibration, evaluation, impact, deployment
tests/          unit and invariant tests
```

The dataset is not committed (`data/` is git-ignored).

## Limits

- A listing is evidence that a web page made a claim, not proof that the service runs today; the app says so on every
  card and turns the uncertainty into questions to ask by phone.
- Distances are straight-line, not road travel time.
- Patient prices are rarely documented; a price is a web quote to confirm by phone.
- Verification leads and coverage gains are planning estimates: they assume a facility confirms the service.
- Public facilities are under-represented, so rural gaps are partly gaps in the data.
- Claim rules are English-only and calibrated on this table.

## Credits

Parsing helpers in `carematch/textutil.py` are adapted from Charlie's search MVP
(`Sa1kyo121/carematch-india`, branch `feature/search`). Data: Virtue Foundation facility dataset, India Post PIN
directory and NFHS-5 district indicators, as provided for the challenge.

[Recording guide with the Delhi and three-call scenarios](docs/video_demo.md)
