# workflows/apply-batch.md — Batch Application

Generates `.tex` CVs for N jobs selected from the `workflows/daily.md`
table. Generic — reads `profile/candidate.yaml` + `rules/`, never hardcoded
data.

## Input

- A list of numeric indices (e.g. `1,2,3,4,8,10,20`) from this session's
  `/daily` table, OR a URL pasted directly (manual flow).

## Flow per job

### 1. Fetch the posting

First make sure the posting is still open — a CV for a dead posting is pure
waste:

```bash
python3 scripts/check_liveness.py <url>   # exit 2 = closed
```

`closed` → don't fetch, don't generate; report it as excluded ("vaga
encerrada"). `uncertain` (e-mail, pasted post, fetch failure) → carry on, but
say so in the report. LinkedIn signals closure by redirecting to
`trk=expired_jd_redirect`, Gupy by `"status":"closed"` in the page JSON; the
checker knows both.

If already collected during the scrape with the full description, use it
directly. Otherwise, WebFetch the URL (see `rules/job-evaluation.md` →
Fetching the Full Description for the fallback on problematic domains).

### 2. Extract requirements

List must-have and nice-to-have requirements for the job.

### 2.5 Gate — deal breakers and real score

Use `rules/job-evaluation.md`, with the full description in hand:

1. Check `profile/candidate.yaml → preferences.deal_breakers` against the
   full description (not the search tag). If it matches any: **don't
   generate a CV**, mark as excluded in the report with the reason.
2. Read the years of experience the JD asks for — titles never say it, and
   Gupy rejects on the spot with an eliminatory question on time of
   experience (Deliver IT asked 5+, rejected immediately):

   ```bash
   python3 scripts/jd_years.py jd.txt   # {"required": N, "verdict": "within|above|unknown", ...}
   ```

   `above` on a Gupy posting → **don't generate a CV**, exclude with the
   quoted evidence. `above` elsewhere → keep going, but add it to the gap
   table as `partial` (the requirement is real; a human may still read on).
   `unknown` → most JDs don't say. It is not a guarantee: Deliver IT's 5+
   years only existed in Gupy's eliminatory question, never in the JD text.
3. Calculate the real score (full gap table). If < 60%: **don't generate a
   CV**, mark as excluded with the score and the main reason for the drop.
4. Only proceed to step 3 if it passed all of the above.

### 3. Generate the CV

**Gupy (`*.gupy.io`): skip this step.** Gupy applies with the candidate's
platform profile and never asks for a CV upload, so a `.tex` there is wasted
tokens and compile time. The gate (2.5) still runs, the form answers (4.5)
still apply, and step 4 still saves the metadata, with `"cv_tex": null`.
`compile-all.sh` skips it, and `/confirm` treats it as `CV? = No`.

Read `rules/cv-rules.md` + `profile/candidate.yaml` +
`templates/cv_template.tex`.

Get the application's slug first — never invent this name yourself. The
compile step, the local dedup in `workflows/daily.md` and the local check in
`workflows/confirm.md` all resolve the same application from company + role,
and they only find each other if the name comes from one place:

```bash
python3 scripts/application_id.py "<company>" "<role>"
```

Produce `documents/cv/main_<slug>.tex` (the slug carries the role, so two
different roles at the same company in the same batch can't silently
overwrite each other's `.tex` before `compile.md` ever archives them) with:
- [ ] Summary personalized for the job
- [ ] Skills ordered by overlap with the job's stack
- [ ] 4-6 experience bullets, most relevant first
- [ ] Projects selected by stack overlap (see `rules/cv-rules.md`)
- [ ] Education and Languages — copied exactly from `profile/candidate.yaml`
- [ ] Soft skills — exactly the profile's, bilingual format
- [ ] Exactly 1 A4 page
- [ ] No data outside the profile

### 4. Save metadata

Create `daily/<date>/<slug>.json`, reusing the exact slug from step 3 —
canonical schema, field names can't change (`workflows/compile.md` depends on
them):

```json
{
  "empresa": "Company Name",
  "cargo": "Job title",
  "slug": "company_name_job_title",
  "url": "https://...",
  "data": "YYYY-MM-DD",
  "cv_tex": "documents/cv/main_company_name_job_title.tex",
  "score": 82,
  "gaps": [
    {"skill": "AWS", "status": "absent", "nota": "Identified gap"},
    {"skill": "Kafka", "status": "partial", "nota": "Concepts, no hands-on practice"}
  ],
  "stack": ["Node.js", "TypeScript", "PostgreSQL"],
  "nivel": "Mid-level",
  "fonte": "LinkedIn",
  "requisitos_full": 7,
  "requisitos_partial": 2,
  "requisitos_absent": 1,
  "total_requisitos": 10
}
```

### 4.5 Application form questions

If the candidate brings the form's questions (salary, work model, years per
stack, "why us"), answer them by `rules/application-answers.md`: facts copied
from `profile/candidate.yaml → application_answers`, open answers written per
job, and everything saved to `documents/applications/<slug>/form-answers.md`.

### 5. Partial report

- Passed the gate: `✓ Company — CV generated — <url>`
- Excluded at the gate: `✗ Company — excluded, real score 33% (reason)` —
  no `.tex` generated, no effort wasted on a CV that shouldn't have gotten
  this far.

At the end: "X CVs generated, Y excluded. Run `workflows/compile.md` for
the generated ones."
