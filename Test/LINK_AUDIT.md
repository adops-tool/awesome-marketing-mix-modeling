# Link Audit — Questionable Links

**Last audit:** 24 December 2026 (full audit 17:31–17:37 UTC; questionable entries re-verified 18:29–18:30 UTC)
**Scope:** every URL in `README.md` (195 unique URLs after PR #5), plus the GitHub links in `CONTRIBUTING.md` / `CODE_OF_CONDUCT.md`.
**Related:** PR #5 ("Remove two dead links: simba-mmm and Recast Research") removed the only two entries that were **100% dead** at audit time.

## Rules used for this audit

- An entry is removed **only** if it is definitively dead: a confirmed HTTP 404 (or equivalent) reproduced by at least two independent methods (e.g. GitHub API + web URL, origin HTTP headers + direct page fetch).
- Anything inconclusive — bot walls (403/503/captcha to automated checkers), transient errors, checker false alarms — is **kept** in the list and documented here instead.
- A link that opens (HTTP 200) but points to the wrong resource is **not** deleted either; it is flagged below for a maintainer fix.

## Verdict summary

| Category | Count | Action |
|---|---|---|
| Verified alive, no issues | 195 − (rows below) | Keep, nothing to do |
| Wrong destination (opens, wrong paper) | 1 | Keep for now; fix the ID — see BLOCKER below |
| Bot-wall / automated-checker failures, alive for humans | 5 groups | Keep; expect false alarms from link checkers |
| Fragile URLs that trip naive checkers, verified alive | 4 | Keep |
| Template placeholders flagged by checkers (not list entries) | 2 | Keep (by design) |
| New 100%-dead links found in this rerun | 0 | Nothing removed in this change |

## BLOCKER — link opens, but points to the wrong resource

### Johansson, Shalit & Sontag (2016) — wrong arXiv ID

- **Entry:** "Johansson, Shalit & Sontag (2016) – Learning Representations for Counterfactual Inference" in *Heterogeneous effects & double machine learning*
- **URL in list:** https://arxiv.org/abs/1505.02428
- **What it actually opens:** "Live Inspection of Spreadsheets" by Daniel Kulesz, Fabian Toth & Fabian Beck (2015) — a software-engineering workshop paper, unrelated to the entry.
- **Evidence:** arXiv API and the abstract page both return the spreadsheet paper for `1505.02428`; the described paper ("Learning Representations for Counterfactual Inference", Johansson / Shalit / Sontag, ICML 2016) is **arXiv:1605.03661**.
- **Why it was not removed:** the link responds with HTTP 200, and the entry itself refers to a real, relevant paper. Per the audit rules above, wrong-destination links are flagged, not deleted.
- **Recommended fix:** change the URL to `https://arxiv.org/abs/1605.03661` in a follow-up PR.

## WARNING — automated checks fail (bot walls), but pages are alive for humans

These URLs return 403/503/captcha responses to headless checkers. A naive link checker (lychee, awesome_bot, etc.) will report them as broken, but they resolve and load normally in a browser. **Do not remove on checker output alone.**

### Springer book page — 503 to bots

- **Entry:** "Market Response Models: Econometric and Time Series Analysis — Hanssens, Parsons & Schultz"
- **URL:** https://link.springer.com/book/10.1007/b109775
- **Observed:** `HTTP 503 Backend is unhealthy` (Varnish) to automated header checks, repeatedly (17:34 and 18:30 UTC); direct fetches also blocked.
- **Why kept:** the DOI `10.1007/b109775` is registered (Crossref record exists), doi.org redirects to this page, and the page is indexed with full bibliographic details (title, authors, ISBNs match the entry). This is publisher bot protection, not a dead link.

### r/Bayesian on Reddit — 403 edge block

- **Entry:** "r/Bayesian" in *Communities & forums*
- **URL:** https://www.reddit.com/r/Bayesian/
- **Observed:** `HTTP 403 Blocked` from Reddit's edge for datacenter/automated clients (17:34 and 18:30 UTC).
- **Why kept:** standard Reddit bot blocking; no 404 evidence anywhere. The subreddit exists and loads for normal clients.

### msi.org root — Cloudflare challenge

- **Entry:** "Marketing Science Institute"
- **URL:** https://www.msi.org/
- **Observed:** `HTTP 403 Forbidden` with `Cf-Mitigated: challenge` (Cloudflare bot challenge) to automated clients (17:34 and 18:30 UTC).
- **Why kept:** the same domain serves linked subpages fine — e.g. the MSI Working Paper 26-106 entry page (`/working-paper/open-source-media-and-marketing-mix-modeling-overview-challenges-opportunities/`) was fetched successfully with matching title and abstract.

### otexts.com/fpp3 — captcha interstitial for simple fetchers

- **Entry:** "Forecasting: Principles and Practice — Hyndman & Athanasopoulos"
- **URL:** https://otexts.com/fpp3/
- **Observed:** `HTTP 202 Accepted` with `SG-Captcha: challenge` to simple header checks (17:34 and 18:30 UTC).
- **Why kept:** a browser-like fetch of the same URL returns the full book homepage ("Forecasting: Principles and Practice (3rd ed)", updated 05 December 2026). SiteGround captcha for bots only.

### Kaggle links — captcha/login wall for header checkers

- **Entries:** all 12 Kaggle URLs in *Synthetic Data & Public Datasets* / *Tutorials* (datasets, competitions, one notebook).
- **Observed:** simple header checks receive a Google reCAPTCHA challenge page (`server: ESF`, recaptcha CSP) with HTTP 200 — i.e. a headless checker can neither confirm nor deny these URLs.
- **Why kept:** every Kaggle page was verified live by full page fetch or exact-URL search evidence (dataset titles, file listings, and — for `arketing-campaign` — ongoing daily view activity in Nov–Dec 2026).
- **Sub-note — `rodsaldanha/arketing-campaign`:** the slug *looks* like a typo ("arketing") but it is the dataset's real Kaggle slug; the dataset page loads normally. Do not "fix" or remove it.

### Note on DOI publisher targets (class behavior)

All 36 DOIs in the list resolve correctly through doi.org (302 to the publisher). Several publishers (INFORMS, SAGE, OUP, Elsevier, Wiley, tandfonline, ACM, Springer, PNAS…) then answer bot clients with Cloudflare 403 challenges. The DOI resolution — not the publisher's bot response — is the meaningful check here; all DOIs passed it.

## NOTICE — fragile URLs that trip naive checkers, verified alive

### Old Google Research archive PDFs (double-slash path)

- **Entries:** Wang et al. (2017) hierarchical Bayesian MMM; Kerman, Wang & Vaver (2017) geo-experiments paper
- **URLs:**
  - https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45999.pdf
  - https://static.googleusercontent.com/media/research.google.com/en//pubs/archive/45950.pdf
- **Observed:** some fetchers fail on the direct `static.googleusercontent.com` URL (note the `en//pubs` double slash), and simple header tools reject the query. However, the canonical `research.google.com/pubs/archive/45999.pdf` (resp. `45950.pdf`) returns `301 →` the exact URL above, followed by `200 OK`, `Content-Type: application/pdf` (1,159,445 and 705,288 bytes respectively; re-verified 18:30 UTC). Full PDF text was also fetched and matches both entries.
- **Verdict:** alive. Listed here because checker behavior on these URLs is inconsistent.

### UCI dataset URL containing `+`

- **Entry:** "Internet Advertisements (UCI)"
- **URL:** https://archive.ics.uci.edu/dataset/51/internet+advertisements
- **Observed:** naive URL/query parsers decode `+` as a space and report failure. The page itself loads normally (full dataset page fetched: "Internet Advertisements", 3,279 instances).
- **Verdict:** alive; keep the `+` (it is part of the canonical UCI path).

### Very long research.google.com publication slug

- **Entry:** Jin et al. (2017) Bayesian MMM with carryover and shape effects
- **URL:** https://research.google/pubs/bayesian-methods-for-media-mix-modeling-with-carryover-and-shape-effects/
- **Observed:** header-checker queries error out on this long slug. A direct page fetch returns the correct paper page (title and authors match the entry).
- **Verdict:** alive; checker limitation only.

### Alive but stale documentation (awareness only)

- **Karpiu Documentation** — https://edwinng.com/karpiu/ returns 200 (GitHub Pages), but `Last-Modified: 23 May 2024`; content has not been touched since. Entry remains accurate as a link, but the docs may lag the package.
- **Robyn Documentation** — https://facebookexperimental.github.io/Robyn/ returns 200; `Last-Modified: 20 Dec 2024`.

## FALSE POSITIVES — placeholders, not list entries

Link checkers flag these with 404, but they are documentation examples inside the Contributing format block, not awesome-list entries. They must stay:

- `https://github.com/org/repo` — placeholder in the submission-format example (`README.md` Contributing section and `CONTRIBUTING.md`).
- `https://example.com` — same example block.

## Verified consistent — archived GitHub repositories

GitHub marks 5 listed repositories as archived. All five are explicitly described as "archived" in their entries, consistent with the list policy (README "About" section). No action needed:

- `google/lightweight_mmm` — entry says "Google's archived lightweight Bayesian MMM library"
- `google/matched_markets` — entry says "Google's archived Python research code"
- `google/GeoexperimentsResearch` — entry says "Google's archived R package"
- `wayfair/pylift` — entry says "Wayfair's archived uplift modeling package"
- `google-marketing-solutions/fractional_uplift` — entry says "archived Python package"

All other listed GitHub repositories (93 unique owner/repo pairs) return HTTP 200 from the GitHub API and are not archived/disabled. The only non-200 is the `org/repo` placeholder above.

## Removed earlier (PR #5) — rechecked 24 Dec 2026, still dead

Kept here for traceability; these are **not** in the list anymore:

| Entry (removed) | URL | Recheck |
|---|---|---|
| simba-mmm | https://github.com/getsimba-ai/simba-mmm | GitHub API still 404 (owner and repo do not exist) |
| Recast Research (root) | https://research.getrecast.com | Origin still returns HTTP 404; subpages on the same host (e.g. `/geolift-sim-study`) still return 200 |

## How to re-run this audit

1. **GitHub links:** `GET https://api.github.com/repos/{owner}/{repo}` for each `github.com` URL; also check the web URL for subpaths (`/tree/...`, `/discussions`). Treat 404 from both as dead.
2. **DOIs:** follow `https://doi.org/{doi}`; a 302 to a publisher means the DOI is registered. Ignore publisher-side bot challenges (403/503).
3. **arXiv:** use the arXiv API (`export.arxiv.org/api/query?id_list=...`) and compare returned titles/authors with the entry text — this also catches wrong-ID mismatches like the BLOCKER above.
4. **Websites/datasets/docs:** HTTP header check plus a direct browser-like fetch. Remove only on a definitive, reproducible 404 confirmed by both; record everything else here with the observed status, timestamp, and reason for keeping.
