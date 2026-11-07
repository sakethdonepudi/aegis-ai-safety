# DB2HACK FINAL SUBMISSION AUDIT

**Audit date:** 8 November 2026  
**Audited application commit:** `6a25fc5518bacf329f53ee0e4969847e2217ac5d`  
**Public demonstration:** https://aegis-research-verification.vercel.app/  
**Organizer PR:** https://github.com/KunalGolaIBM/IBM_Db2_TechX_Project_Submission/pull/31  
**Official form supplied for audit:** https://forms.gle/n8GQL4tg7Yzftwu39

---

## 1. Overall submission status

**READY WITH MANUAL CONFIRMATION**

All technical and repository requirements audited here pass. The only mandatory item
that cannot be verified from the available evidence is **Google Form submission
confirmation**. The form must be submitted by the user; no confirmation record exists in
the workspace.

The public site is an **interactive demonstration**, not a fully live hosted Db2
application. That distinction is clearly disclosed on the site, in the README, in the
organizer PR, and in the submitted documentation.

---

## 2. Requirements compliance matrix

| Requirement | Evidence | Status | Action needed |
|---|---|---|---|
| Solo participation | One team member in `submission.json`; solo project stated in slides and LinkedIn post | PASS | None |
| Functional application | Local live smoke test: session #741, 3 claims, 0 errors; public demo works | PASS | None |
| Meaningful IBM Db2 integration | `ibm_db`; six AEGIS tables; integration tests 2 passed; live counts below | PASS | None |
| Approved AI framework integration | LangChain used for claim extraction and verification in application code | PASS | None |
| Public source-code repository | GitHub repository is public; main accessible | PASS | None |
| Official organizer pull request | PR #31 open, MERGEABLE, correct base/head, submission folder only | PASS | None |
| Required `README.md` | Present in submission folder; setup, results, limitations | PASS | None |
| Required `architecture.md` | Present in submission folder; full component/data-flow/schema description | PASS | None |
| Required `submission.json` | Valid JSON; matches organizer schema; local validator passes | PASS | None |
| Required `.env.example` | Present; placeholder values only | PASS | None |
| Project screenshots | Five live-site screenshots in `docs/screenshots/` and organizer submission | PASS | None |
| LinkedIn publication | Public post URL resolves; authentic screenshot shows post content, IBM Db2, LangChain, hashtags | PASS | Keep screenshot for form |
| Architecture document | `AEGIS_Architecture_Document.pdf`, 4 pages, 35 KB, opens correctly | PASS | Upload to form |
| Presentation | `AEGIS_Db2IBM.pptx`, 7 slides, 187 KB, valid PPTX, newspaper-style | PASS | Upload to form |
| Google Form submission | No confirmation evidence; form returned HTTP 401 to unauthenticated client | **UNVERIFIED** | **User must submit and retain confirmation** |
| Optional live demo URL | Public HTTPS interactive demo verified | PASS | Disclose demo mode |
| Optional video | No video provided; five-minute script exists | NOT APPLICABLE | Optional |
| Application screenshots under form limits | All screenshots < 10 MB | PASS | None |
| Architecture file under 10 MB | 35 KB | PASS | None |
| Presentation under 100 MB | 187 KB | PASS | None |
| LinkedIn screenshot under 10 MB | 185 KB | PASS | None |
| IBM Db2 installation screenshot | `IBM Db2 Installation.png`, 3420×2224, shows running Db2 instance | PASS | Upload to form |

---

## 3. Public repository status

| Check | Result |
|---|---|
| Repository visibility | **PUBLIC** |
| Default branch | `main` |
| Audited commit | `6a25fc5518bacf329f53ee0e4969847e2217ac5d` |
| Working tree | Clean at audit time |
| README | Explains product, setup, Db2/LangChain, results, limitations |
| Architecture docs | `docs/architecture.md` and submitted `architecture.md` |
| `.env.example` | Placeholder-only (`change-me`, empty API key) |
| Source code | Backend, frontend, database, tests, evaluation harness present |
| LICENSE | MIT present |
| Screenshots | New authentic landing/workspace/results/evidence/mobile images |
| GitHub Actions | Latest `main` CI run: **success** |

**Secret exposure:** No tracked `.env`, private keys, API keys, or real Db2 passwords
found. `DB2_PASSWORD` occurs only as documented placeholder values
(`change-me`, `choose-a-local-password`, `...`, `your-existing-db2-password`).

---

## 4. Organizer PR status

| Check | Result |
|---|---|
| PR number | **#31** |
| State | **OPEN** |
| Mergeable | **MERGEABLE** |
| Base / head | `main` ← `sakethdonepudi:submission/aegis-ai-safety` |
| Head commit | `e2e16cfa145c55b87b2df01d9da56a4a57f50eac` |
| PR title | `[Submission] aegis-ai-safety: AEGIS Research Verification Framework` |
| Files outside submission folder | **None** |
| Required organizer checks | **No checks reported on branch** |
| Local validator | **PASSED** |
| PR description | Complete; includes public demo, results caveats, Db2/LangChain details |

**Exact validator output:**

```text
Validating 1 submission folder(s)...

Checking: submissions/aegis-ai-safety
  ✅ PASSED all validation checks.

==================================================
ALL VALIDATION CHECKS PASSED.
```

No organizer CI workflow reported a failure. There are simply no checks configured for
this submission branch.

---

## 5. IBM Db2 integration evidence

Code:

- `backend/app/db/connection.py` — IBM `ibm_db`, DSN settings, prepared statements,
  transactions, rollback, cleanup.
- `backend/app/db/repository.py` — all SQL for documents, passages, sessions, claims,
  results, evidence links.
- `database/schema.sql` — six tables: `DOCUMENTS`, `PASSAGES`,
  `VERIFICATION_SESSIONS`, `CLAIMS`, `VERIFICATION_RESULTS`, `EVIDENCE_LINKS`.
- `backend/app/services/evidence_retrieval.py` — evidence retrieval over Db2 passages.

Live verification during this audit:

```text
Tables: CLAIMS, DOCUMENTS, EVIDENCE_LINKS, PASSAGES,
        VERIFICATION_RESULTS, VERIFICATION_SESSIONS
Rows: DOCUMENTS 5,186; PASSAGES 9,446; SESSIONS 4;
      CLAIMS 8; RESULTS 8; EVIDENCE_LINKS 9
Latest session: #741 COMPLETED, 248,127 ms
Evidence relationships: CONTEXT 3, CONTRADICTS 3, SUPPORTS 3
```

Integration test:

```text
tests/test_integration_db2.py ..    [100%]
2 passed in 17.74s
```

Db2 is used as the primary store and retrieval source, not as a cosmetic mention.

---

## 6. LangChain integration evidence

- `backend/app/services/llm.py` imports `ChatPromptTemplate`, `ChatOpenAI`,
  `StrOutputParser`, and constructs the LangChain chain.
- `backend/app/services/claim_extraction.py` calls `LLMClient.complete` to extract atomic
  claims as structured JSON.
- `backend/app/services/claim_verification.py` calls LangChain to verify each claim
  against retrieved Db2 passages and requires structured JSON with passage IDs.
- `backend/app/services/pipeline.py` wires extraction, Db2 retrieval, verification,
  guards, persistence, and report generation into the API path.

This is functional application code, not documentation-only prose. The reported runs use
local Ollama `qwen2.5:7b-instruct` through the OpenAI-compatible endpoint.

---

## 7. Public website status

**Deployment type: INTERACTIVE DEMONSTRATION** (Vercel Hobby).

| Check | Result |
|---|---|
| HTTPS | **200** |
| Login required | No |
| Landing page | Renders |
| Headline | “The paper exists. Does the evidence?” |
| Typography/images | Render correctly |
| Desktop | 1440 px verified |
| Mobile | 320 / 360 / 390 / 414 px verified, no horizontal overflow |
| Tablet/desktop widths | 768 / 1024 / 1440 px verified |
| Navigation | How it works, Try AEGIS, GitHub all present |
| GitHub link | Points to `sakethdonepudi/aegis-ai-safety` |
| Example workflow | “Try an example” opens recorded session #741 |
| Claims | 3 claims reviewed: 1 supported / 1 contradicted / 1 insufficient |
| Evidence inspection | Real BERT passages, page references, relationships |
| Broken routes | None observed |
| Console errors | None |
| Exposed credentials | None found in frontend bundle/page |
| Local API calls from public page | **None**; showcase mode is explicit |

The site labels the experience **Demo** and **Interactive demonstration**, states
“Recorded Db2 session #741”, and explains that live verification requires the backend,
IBM Db2, and inference service. No public Db2 connectivity is claimed.

---

## 8. Benchmark reporting integrity

Stored artifacts match the published wording:

| Report | Stored evidence | Published wording | Status |
|---|---|---|---|
| SciFact development subset | 100 claims; macro F1 0.678006; accuracy 0.700 | “100-claim development subset; macro F1 0.678” | PASS |
| Controlled suite | 40/40, 0 errors | “40/40 on a small controlled suite” | PASS |
| Hallucination suite | 10/10 | “10/10 controlled cases” | PASS |
| Backend tests | 64 passed, 2 skipped | Stated as backend tests | PASS |
| Real Db2 integration | 2 passed | Stated as real-Db2 integration | PASS |
| Integrity audit | selection label-agnostic; no gold fields; 139/139 cited passages valid | Described as integrity audit | PASS |

Checks:

- SciFact is described as **development subset**, not hidden-test or general accuracy.
- The 40/40 controlled result is **not** generalized to arbitrary scientific claims.
- Limitations (local 7B model, contradiction recall, demo-only public deployment) are
  disclosed.
- No unsupported performance claims were found in README, site, slides, or PR body.

---

## 9. Submission assets

| Asset | Path | Size | Validity |
|---|---|---:|---|
| Architecture PDF | `/Users/sakethdonepudi/Downloads/AEGIS_Architecture_Document.pdf` | 35 KB | 4 pages; opens with PyMuPDF |
| Presentation | `/Users/sakethdonepudi/Desktop/Github/IBM DB2 Hack/AEGIS_Db2IBM.pptx` | 187 KB | Valid PPTX; 7 slides; unzip integrity passed |
| LinkedIn post screenshot | `/Users/sakethdonepudi/Downloads/AEGIS_LinkedIn_Post_Proof.jpg` | 185 KB | 2048×1234 JPEG; authentic post proof |
| LinkedIn announcement image | `/Users/sakethdonepudi/Downloads/AEGIS_LinkedIn_Announcement.png` | 1.1 MB | 1672×510 PNG |
| IBM Db2 installation screenshot | `/Users/sakethdonepudi/Downloads/IBM Db2 Installation.png` | 359 KB | 3420×2224 PNG; running instance visible |
| Application screenshots | `docs/screenshots/` | < 1 MB each | Landing, workspace, results, evidence, mobile |

All files are under the stated limits and use valid extensions. The architecture PDF and
PPTX are accurate and consistent with the application.

---

## 10. Google Form confirmation status

**UNVERIFIED: USER CONFIRMATION REQUIRED.**

- The supplied form URL is:
  `https://forms.gle/n8GQL4tg7Yzftwu39`
- It resolves to a Google Forms endpoint, but an unauthenticated request returned
  **HTTP 401**. This may be an access restriction or sign-in requirement; it is not
  evidence of submission.
- No saved-form confirmation, receipt, email, or “response recorded” screenshot was
  found in the workspace or expected asset locations.
- The organizer repository still uses the placeholder
  `[GOOGLE_FORM_LINK_TO_BE_ADDED]`; the URL above was supplied directly for this audit.

A saved draft does not count as submitted. Do not represent the form as submitted until
the user confirms it.

---

## 11. Outstanding risks

1. **Google Form is the only submission-blocking item.** Without confirmation, the
   submission is not complete, even though the PR and application are ready.
2. **Public deployment is demonstration-only.** Judges may expect live verification;
   the page discloses the limitation, but the live backend is not public.
3. **No organizer CI checks are configured** on the submission branch. Local validation
   passes; organizer review is still required.
4. **Organizer README deadline conflicts.** The organizer README states 29 October 2026,
   while the audit brief states 10 November 2026, 5 PM IST. The later deadline should be
   confirmed with organizers.
5. **LinkedIn public accessibility is subject to LinkedIn’s sign-in wall.** The post URL
   resolves and the screenshot is authentic, but anonymous full-page viewing may require
   login.
6. **Live demo/video optional.** No video was produced; a five-minute script exists.

---

## 12. Exact manual actions still required

1. Open the official Google Form:
   `https://forms.gle/n8GQL4tg7Yzftwu39`
2. Enter the project and team details, GitHub URL, PR #31 URL, demo URL, and LinkedIn
   profile/post URL.
3. Upload:
   - `AEGIS_Architecture_Document.pdf`
   - `AEGIS_Db2IBM.pptx`
   - `AEGIS_LinkedIn_Post_Proof.jpg`
   - `IBM Db2 Installation.png`
   - application screenshots if requested
4. Confirm individual/solo work.
5. Submit the form.
6. Save the submission confirmation/receipt and a screenshot of the completed form.
7. Confirm the actual deadline with organizers if the 29 October vs 10 November
   discrepancy matters.

Do **not** submit the form on the user’s behalf without explicit approval.

---

## Final verdict

**READY WITH MANUAL CONFIRMATION**

Technical requirements, repository, organizer PR, public demonstration, Db2/LangChain
integration, evaluation artifacts, and submission assets are verified. The Google Form
submission remains unconfirmed and must be completed by the user.
