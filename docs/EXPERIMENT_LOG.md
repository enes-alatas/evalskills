# Experiment log

## 2026-11-07 — setup
- Workstation: Debian 12, no Docker, no user namespaces (bwrap fails), 0 capabilities. Egress via proxy:
  github/pypi/npm/api.anthropic.com reachable; integrate.api.nvidia.com and astral.sh blocked (403).
- SkillEvaluator 0.8.0 @ d136a597c547 (NVIDIA/SkillEvaluator main, 2026-11-07). Run via `uv run --python 3.13` from checkout.
- No provider key in env -> only keyless Tier 1 (static) possible. Tier 3 also needs an isolated sandbox
  (docker / modal / e2b / daytona); `local` mode would run untrusted skills on host under no sandbox here -> refused.

## E1 — Tier 1 static pilot (5 skills: anthropics pdf/docx/xlsx/pptx, openai pdf)
- Runtime 5–66 s/skill (docs/xlsx/pptx ~60 s: many bundled scripts). Cost $0 (no model calls).
- All 5 exit 1 / overall "failed" under the default policy. Causes, none of which are skill-quality signals:
  1. `SCHEMA.author_missing` is overridden to **high** in the default (NVIDIA publication) profile -> any skill without
     `metadata.author` fails. Most public skills don't set it.
  2. SkillSpector 2.13.3 marks analysis `partial` when SKILL.md code samples mention example filenames
     (`PdfReader("document.pdf")` -> `reference_missing`) -> Security Scan = INCOMPLETE. Environment/tool artifact.
- The deterministic quality score (0–100, 4 weighted dimensions: correctness .35, discoverability .25,
  reliability, efficiency) is produced for every skill and is the usable structural signal.
- Decision (provisional): never rank on Tier 1 overall pass/fail. Show structural quality score; show security
  findings by severity separately; show scanner INCOMPLETE explicitly.

## E2 — Tier 1 static pilot, full (38 skills, 9 categories, 8 repos)
- 38/38 produced reports. Median 7.1 s, max 117 s (cloudflare-deploy: big references tree). 717 s total. $0.
- Every skill fails `Schema & Repository Governance` (author metadata = high under the default policy) -> SkillEvaluator
  `overall_status` = failed for 38/38. It doesn't discriminate between skills; it's kept out of ranking.
- Security Scan: 20 failed, 15 incomplete (SkillSpector `partial`), 4 passed. Raw finding counts are dominated by
  repetition (netlify-deploy: 85× the same "unpinned npx" rule) -> the leaderboard counts distinct finding types.
- Secrets/PII hits (cloudflare-deploy: 2 critical Gitleaks, 7 critical PII) all sit in `references/*.md` API docs.
  They look like documentation examples. Not verified by eye on purpose: matched lines are stripped from public reports
  (`report.public.json`), and the full reports stay private.
- Quality score range 71.5–92.2 (median 83.0). It's narrow, so differences of 1–2 points mean little. skill_type mix:
  18 guide-only, 9 script-based, 7 hybrid, 5 resource-based.

## E3 — repeat-run stability (6 skills × 3 runs, same commit)
- Quality score: identical across all runs (deterministic). Duration varies by ±5 %.
- Security findings: identical in 17/18 runs. In 1/18, SkillSpector exited with code 2 ("diagnostics redacted"), and
  that run reported 0 security findings with Security Scan = incomplete. **A transient scanner crash looks like a
  clean result unless it's detected.**
  -> The pipeline now detects `unexpected exit code` scanner errors, retries once, records attempts, and the UI shows
  "scanner error" instead of counts.

## E4 — batch 2 (43 skills: forks, NVIDIA, Composio, more categories). Catalog is now 82 skills, 8 publishers
- 43/43 completed. The rerun of systematic-debugging (crashed in E3) completed cleanly.
- Median structural score by publisher: NVIDIA 95.6 (n=6), obra 89.8, HF 87.0, ToB 86.2, vercel 83.8, openai 83.0,
  Composio 81.5, anthropics 79.2. **The rubric rewards NVIDIA's SKILL.md conventions** (version, metadata.tags,
  "Use when…" triggers, script tables). A high score means "follows the house format", not "more useful".
- Fork comparisons:
  - webapp-testing (Composio fork of anthropics; only LICENSE.txt differs): identical score 81.5 and identical
    security findings. Good, the score is reproducible across copies.
  - mcp-builder (the fork's SKILL.md and reference docs diverged): same 81.5, security high findings 4 vs 3. **The
    structural score is coarse and doesn't notice substantive content edits.**
  - skill-creator: anthropics upstream (77.2) has grown (agents/, longer SKILL.md) vs. the older copies at
    Composio/openai (81.5). Adding material can lower the structural score (efficiency/length penalties).
  - pdf: anthropics 74.0 vs openai 84.8, with different content. Within-category structural differences are real but
    narrow, and say nothing about task success.
- Conclusion: structural score is fine as a hygiene ranking but must not be presented as quality of outcomes. Tier 3
  with shared category tasks is needed for "which pdf skill is better".

## E5 — auto-generated eval cases (keyless template mode, 4 skills)
- `create-eval-dataset --full --no-llm` gave 3 cases per skill. Each prompt is the skill's own description pasted into
  a template ("Use pdf to use this skill whenever the user wants…"). There are no input files and no checkable
  outcome. `expected_script` is just the first script found (pdf -> fill_pdf_form_with_annotations.py).
- Verdict: these test whether the agent routes to and reads the skill, not whether the skill helps. Every skill gets
  its own cases, so the scores are **not comparable** across skills. LLM-generated cases (needs a key) are untested.
- -> Shared category task sets with fixtures and a deterministic grader (`shared-tasks/documents-pdf`: extract invoice
  fields, merge 2 PDFs, create 1-page PDF, plus a negative case). The grader was self-tested on correct and incorrect
  outputs, including a pypdf-merged file. `pipeline/tier3.py` replaces a skill's evals/ with the shared set and runs
  Tier 3 with the baseline arm on. It has only been dry-run, because there's no key or sandbox yet.

## E6 — batch 3 (41 skills, 9 new repos: marketing, SEO, cybersecurity, research, agents, more NVIDIA)
- 41/41 completed. Catalog: 123 skills from 17 repos. K-Dense-AI/scientific-agent-skills was skipped (460 MB > size cap).
- All Tier 1 work so far: 136 runs, 2594 s compute, median 8.1 s, p90 52 s, $0.
- Structural score over 123 skills: min 71.5, median 86.2, max 98.8.
- Two copies of planning-with-files in the same repo (.agents vs .mastracode) score 74.5 vs 76.8. Small format
  drift between copies moves the score by about 2 points, the same size as many rank gaps. Ranks within ±2 should be
  read as ties.
- render-deploy (pilot, before the retry existed) had a SkillSpector crash recorded. It was re-run with retry.
- Added `shared-tasks/testing-debugging`: a fixture module with 2 planted bugs, hidden tests, a regression-test
  task and a negative case. Self-test: buggy code scores 0.33 and 0, fixed code scores 1.0 and 1.0.

## E7 — batch 4 (24 skills, 10 new repos) and the duplicate-copy check
- 24/24 completed, 70 s compute, $0. Catalog: 148 skills from 26 repos; structural score min 71.5, median 86.2,
  max 98.8 (unchanged). Adds within-category depth: code-review now 9 skills, testing-debugging 11, frontend 16.
- Also committed: one earlier anthropics/skills `academy-guide` run from an end-to-end submit through the UI.
- Duplicate copies of one skill inside a repo, to test the noise band:
  - career-ops `.claude/` vs `.opencode/`: same tree digest, 85.5 and 85.5. Tier 1 is deterministic on identical
    content; there is no run-to-run noise to speak of.
  - career-ops `.agents/` (SKILL.md reworded, ~260 diff lines): 86.2, Δ0.7.
  - i-have-adhd `skills/` vs `.cursor/` (extra `agents/` dir only): 90.2 and 90.2, Δ0.
  - ponytail `skills/` vs `.openclaw/` (shorter description, `argument-hint` swapped for `homepage`): 86.8 vs 88.0,
    Δ1.2.
- Reading: the score moves only when content moves, and frontmatter-level drift between copies of the same skill
  moves it by 0–2.3 points (4 pairs incl. E6). The ±3 noise band stays. Its source is the score's sensitivity to
  small edits of the same skill; re-running identical content adds none.

## E9 — batch 5 (18 skills, 9 new repos: deployment and infra vendors, skill authoring)
- 18/18 completed, 38 s compute, $0, no scanner crashes. Catalog: 166 skills from 35 repos; structural score min
  71.5, median 86.2, max 98.8 (unchanged). Deployment grows from 7 to 19 skills, skill-authoring from 7 to 9.
- Vendor skills for the same job: Firebase hosting 84.2 vs app hosting 87.8; Terraform style guide 89.8 vs Pulumi
  best practices 85.0; Azure deploy 87.0 vs Azure App Service (Python) deploy 80.0; Cloudflare wrangler 86.8.
- Four skill-creator variants (anthropics 77.2, openai 81.5, ComposioHQ 81.5, microsoft 80.5) span 4.3 points.
  They share an ancestry and differ mostly in packaging, so the structural score again separates format, not
  capability; only shared live tasks could rank them on what they do.

## Change of direction — no self-authored benchmarks (2026-11-09, ADR-0006)
- Enes decided that live runs use SkillEvaluator's own content, and that shared task sets come only from public
  benchmarks we vendor and adapt. The self-authored documents-pdf and testing-debugging sets (E5, E6) are removed,
  and the proposed code-review set (#58) was closed without merging. None of them had run live.
- Live results will therefore be per-skill Skill Lift on each skill's own cases, not comparable across skills,
  until a public benchmark is vendored for a category.

## E10 — same content, two engines: the pinned Tier 1 image against d136a59 (2026-11-11, #65)
- **Why:** the catalog was scored by SkillEvaluator `d136a59`, with scanners provisioned by uv. Deployed scans now run
  in `skillevaluator-tier1@sha256:9d5483…` (#65). A score on the board should not depend on which engine ran it.
- **How:** CI's `engine-parity` job (`scripts/engine_parity.py`) took one completed catalog skill per category (11
  skills, 7 repos), checked out each at its recorded commit, and confirmed the folder digest was unchanged (11/11).
  It then scanned each through the image with the scanner sidecar's command (no network, read-only) and compared
  the summary fields. It ran 4 times on #101 (runs 43018221700, 43022639603, 43024396509, 43025349850), with the same
  outcome each time. $0, no model calls. 168–217 s of scanning per run, against 142 s for the original runs; the
  extra is mostly container start-up.
- **Scores: identical in 11/11, in every run.** Structural score, grade, the four dimensions, overall status and the
  security pill counts (`security.distinct`) were the same for every skill. The all-findings `severity_counts` match
  in 7/11; the other 4 have one more medium, which is the location finding below.
- **One finding differs, but not because of the engine.** In 4/11 skills the image run adds one medium "Skill not in
  standard location (skills/ or team-skills/)" under Schema & Repository Governance. All four catalog records come
  from the 11-07 pilot (pdf, frontend-design, requesting-code-review, test-driven-development). The pilot's 16
  scans ran on folders in place in the repository, so the check passed. Later runs scan a snapshot outside
  `skills/`, and 155 of the 180 catalog records carry the finding. Of the 25 without it, 16 are the pilot, and for
  the other 9 the reason is not yet known. The quality score doesn't count the finding (identical above). It only
  changes the "all findings" total by one. Re-scanning the pilot records would make them consistent; ranking does
  not need it.
- **One check status differs, every time:** for trailofbits `semgrep`, Code Risk Analysis is `incomplete` in the
  image, with the semgrep scanner listed as incomplete (3/3 runs that recorded it). In the catalog it is `passed`.
  Both have 0 findings. This is the one skill in the sample whose own files are semgrep rules and configs. The
  likeliest cause is the image's semgrep needing something the no-network run lacks, but that is unconfirmed. The
  leaderboard shows `incomplete` scans as such, never as a pass, so a re-scan of this skill would show "incomplete",
  not a clean result.
- -> The two engines may share the board. Scores are keyed by engine (METHODOLOGY, "Versioning and re-runs"), so a
  skill re-scanned under the image shows the image as its evaluator.

## E11 — the whole catalog re-scanned under the pinned Tier 1 image (2026-11-11, #110)
- **Why:** the `d136a59` catalog runs never ran semgrep ("Semgrep not installed; skipped", 65/180 reports), so
  Code Risk Analysis there was Bandit-only (#102). The re-scan also found that 30 skills, from the later batches,
  never ran SkillSpector ("skillspector not installed"). The board showed those as Security Scan `incomplete`, never
  as a pass. Deployed scans already use the image (#65), so the board mixed two engines with different coverage.
- **How:** CI's `catalog-rescan` job (`scripts/catalog_rescan.py`, run 43068622669) took each skill's newest record
  (166 skills, 35 repos), checked it out at its recorded commit and confirmed the folder digest was unchanged
  (166/166). It then scanned each through `skillevaluator-tier1@sha256:9d5483…` with the E10 command (no network,
  read-only). The image reports SkillEvaluator `0.7.2`, against `0.8.0` for `d136a59`. That is the image's own
  version string, not an older engine: this digest is the one upstream's 0.8.0 release bundle pins
  (`ci/bundles/0.8.0/skill-checks.yml` at `d136a59`). $0, no model calls. 4,493 s of scanning in total (median 10.7 s per skill), against 2,249 s for the
  original runs; the extra is mostly container start-up. All 166 completed. The new records are appended, and the old
  ones stay as history.
- **Structural scores: identical in 166/166.** The score, grade, dimensions and overall status are the same for every
  skill. A first run showed 4 root-level skills losing 2.5 points on discoverability. That came from the script, not
  the engine: it named the scanned folder differently from the catalog run. Fixed before this run.
- **Security changed for 51 skills, all from scanners that now run:**
  - SkillSpector (Security Scan) ran on the 30 skills that never had it: 16 `failed` with findings, 9 `passed`, and
    5 still `incomplete`. Those 5 are SkillSpector's own "partial analysis" (`reference_missing`): it couldn't
    resolve files or URLs that SKILL.md mentions. As in E1, these are mostly mentions in prose, not files the skill
    ships (see the correction below). That's a tool artifact, not the skill's fault.
  - semgrep (Code Risk Analysis) now runs. 3 skills newly `fail`, on real findings: `shell=True` in webapp-testing
    (anthropics and its ComposioHQ copy) and `child_process.exec` in obra `brainstorming`. 6 come back `incomplete`
    with semgrep as the incomplete scanner, the parse-error case from #102. One (nuwa-skill) goes `failed` →
    `passed`.
  - Code Integrity & Hygiene goes `passed` → `failed` for 2 trailofbits skills, on dead links that point outside the
    skill folder (`../../workflows/…`). The old engine didn't report them.
  - The all-findings `severity_counts` rise for 36 skills, and the security pill counts (`security.distinct`) for 25.
- **Security pills on the board change for 24 skills:** 8 go from incomplete to a clean result. 16 now show a
  medium or high finding where they showed none or a lower one.
- -> The board now has one engine with full scanner coverage, so security results are comparable across the
  catalog. Structural scores were unaffected. `incomplete` is still common: 132/166 pills. In all 132, SkillSpector
  reported partial analysis, whether the check failed or not. 118 of those cite unresolved references
  (`reference_missing`), 42 a parse limit and 2 a timeout; a skill can cite more than one. It is shown as such,
  never as a pass.
- **Correction (2026-11-12):** this entry first said the unresolved references were files outside the skill folder,
  and that scanning the whole repository would fix most of them. A check of every cited line, in the 117 skills
  whose reports list one, at their recorded commits, says otherwise. SkillSpector names up to three per check, so
  this covers 267 lines:
  - 154 name a file in backticks and 95 are other prose: `firebase.json`, "proposal.pdf",
    "2024-10-17-meeting-notes.md". These are mostly files in the user's project, or examples, not files the skill
    ships. 4 of the backtick ones are paths to sibling skills, in 3 NVIDIA doca skills (`doca-setup/SKILL.md`).
  - 9 contain a web URL or a link-like `(URL)` placeholder (7 are real URLs), which a no-network scan can't
    resolve.
  - 5 are links outside the skill folder, in 3 skills (2 trailofbits plugins, 1 openai).
  - 4 are links inside it.
  So a repository-wide scan would change at most 6 skills: the 3 with links outside the folder, and the 3 NVIDIA
  skills if SkillSpector resolves sibling paths that way, which is untested. The cause is SkillSpector's reference resolver treating mentions
  as references, the E1 finding. It's upstream behaviour, not our snapshot.

## E12 — live pilot runs 6 to 8: the agent install and the egress allowlist (2026-11-20, #121, #231, #236)
- Setup: one skill (`addyosmani__agent-skills__skills__debugging-and-error-recovery`), QuixBugs cases, OpenCode on
  NVIDIA Build through the gateway, under gVisor on the shared host. Enes ran every host step. All three runs were
  recorded `failed` (`no lift.json`), with no score. Run 6 made 0 gateway requests.
- **Run 6:** nvm's `install.sh` came from raw.githubusercontent.com. Because the trial image has git, it then
  git-cloned nvm from `github.com`, which the proxy denied. No agent was installed. `github.com` was added (#231).
- **Run 7** started 2 minutes after that merge, without the redeploy, so the proxy still had the old list. The
  redeploy step itself would not have applied it either: each service reads its config once, from a single-file
  bind mount, and `up -d` kept the old container (#234).
- **Run 8** had github.com live (checked inside the container). It ran about 24 minutes, and the proxy denied many
  more hostnames. Enes judged that allowlisting them one at a time wouldn't converge, and opened egress for the
  pilot only (#236).
- -> From here on, pilot trials have open web access, and their lift is read as an upper bound (METHODOLOGY,
  live tier). Each record's `egress` field says which mode it ran under. The proxy logs every host a trial reaches, so the hosts the install really needs can be listed. That
  list is the starting point for an allowlist outside the pilot.


## E13 — the catalog re-scanned with SkillEvaluator v1.0.1 (2026-11-20, #226)
- **Why:** the Tier 1 pin moves from `skillevaluator-tier1@sha256:9d5483…` (0.8.0's bundle, reports 0.7.2) to
  `@sha256:fbff256d…`, the digest upstream's v1.0.1 CI bundle pins (`ci/bundles/1.0.1/skill-checks.yml` at tag
  `v1.0.1`). The image reports `1.0.1`. 1.0 changes Tier 1 scoring, and Enes approved the move on 2026-11-20.
- **How:** CI's `catalog-rescan` job, run 44776285389, with the E11 method. It took each skill's newest record (166),
  checked it out at its recorded commit, confirmed the folder digest, and scanned it with no network, read-only.
  $0, no model calls. All 166 completed. The new records are appended, and the E11 ones stay as history. Every field
  our parser reads is still in all 166 reports, with the same meaning.
- **Structural scores: +1.7 or +1.8 points for 151 skills, unchanged for 14, −1.8 for 1.** Almost all of it is one
  rule: 1.0 no longer deducts for a missing root `version` (a medium QUALITY finding, worth 5 correctness points).
  It is gone from 152 skills. The 14 unchanged skills already declared a version. The one that went down,
  taste-skill (85.0 → 83.2), lost the version deduction but got a new one: "No documented scripts in table format".
  46 grades go up a letter (30 B → A, 16 C → B).
- **Rank:** 76 skills keep their place. 22 move more than 5 places, at most 9 up and 29 down. The big falls are the
  14 skills that already had a version: they stay put while their neighbours gain 1.7 points. Every move is inside
  the ±3-point noise band (METHODOLOGY).
- **Overall status:** 43 skills go `failed` → `passed` and 15 `failed` → `incomplete`. Schema & Repository
  Governance now rates a missing `metadata.author` (120 skills) and an author without an email (22) low or info, not
  high, so it passes for 129 skills. For the 15, a partial SkillSpector scan is what's left. The board shows each
  check's status, not the overall one.
- **Security Scan:** SkillSpector is 2.13.4 (was 2.13.3). Partial scans fall from 132 to 80 skills. The cause is
  mostly fewer unresolved references (`reference_missing`: 118 → 65 skills). 35 skills go `incomplete` → `passed`, 1
  goes `incomplete` → `failed`, and the security pill counts change for 10.
- **#102 (semgrep skill):** Code Risk Analysis is still `incomplete`, but the report now says why: "Semgrep partial
  scan: 1 file(s) could not be fully parsed (scripts/run-scans.sh:6)". The board shows it as
  `Incomplete (semgrep)`, never as a pass. It is a parse limit of semgrep on that file, not our sandbox.
- **New check:** Harness Compatibility. It passes for all 166 skills, with info findings only (the harnesses a skill
  can run in).
- -> Scores across the catalog went up 1.7 points, but the gap between skills didn't change. Don't compare a
  score from before 2026-11-20 with one after: each result names the engine it came from. Skills that already
  declared a version lost their 5-point lead on that rule.

## E14 — live pilot runs 9 and 10: the gateway path, then a retired model (2026-11-20 to 2026-11-25, #121, #240, #252)
- Setup as E12: one skill, OpenCode on NVIDIA Build through the gateway, under gVisor on the shared host, egress open.
  Enes ran every host step.
- **Run 9:** recorded `failed`, with no score. OpenCode called `/v1/responses`, which the gateway doesn't forward. In
  gVisor mode, our runner didn't name SkillEvaluator's gateway-aware OpenCode, so the trial got Harbor's stock agent
  (#240, fixed by #241).
- **Run 10** started 17:23 UTC on 2026-11-20 with #241 in place. The gateway now forwarded the agent's calls, but
  from 17:41 NVIDIA answered every call with `410 Gone`. On 2026-11-25 the 410 body read: the model
  `nvidia/nemotron-3-super-120b-a12b` "has reached its end of life on 2026-10-03T09:00:00Z and is no longer
  available". NVIDIA's model list no longer has it. So it served calls for seven weeks after that date, then
  stopped mid-run. Run 10's record hasn't been reviewed. Whatever status the runner wrote stands, and no score from it
  is used.
- **The replacement** is Enes's choice (#252): `nvidia/nemotron-3.5-super-vl-120b-a12b`, the listed successor, the same
  size by its name (120B, 12B active). One check on 2026-11-25 showed it returns OpenAI-style `tool_calls`. It is a
  reasoning model: on that check it spent its first 50 output tokens reasoning before it called the tool, so its
  reasoning counts against the gateway's `max_output_tokens` (4096). Its answers name the served model as
  `private/nvidia/nemotron-3.5-super-120b-a12b`. Each pilot record keeps the ID we requested.
- -> Runs 1 to 9 all failed with no score, and run 10 lost the model partway through, so there's no result on the
  retired model to compare with. From run 11 on,
  the pilot's agent and judge model is the 3.5 one. A provider can retire a model without warning, so each live result
  is tied to the model it names (METHODOLOGY, live tier).

## E15 — live pilot run 11: the agent works, grading leaves no reward (2026-11-25, #121, #254)
- Setup as E14, on `nvidia/nemotron-3.5-super-vl-120b-a12b`, with `obra/superpowers` systematic-debugging on QuixBugs
  cases. Enes ran every host step. The SSH session dropped partway through, and the run went on to the end anyway.
- **The agent path works end to end** for the first time. In 23 minutes the run made 83 gateway calls (649,558 prompt
  and 29,991 completion tokens), with 0 refused and 0 unmetered, and the token was revoked when it ended. In the trials
  we read, the agent found and fixed the case's bug.
- **No trial was graded.** 10 of the 12 trials ended in Harbor's `RewardFileNotFoundError`, and none of the 12 has a
  `reward.*` file. The other 2 failed in the agent step after the agent had finished. The run is recorded `failed`
  ("no lift.json"), with no score.
- **Why grading wrote nothing is unknown.** The verifier's output lives in Harbor's `_harbor-jobs/`, which
  SkillEvaluator deletes unless `--harbor-keep-jobs` is passed, and our runner didn't pass it. Ruled out: the socket
  proxy. In the run window it refused only Harbor's image OS check, which Harbor skips when it fails, and network
  lookups at teardown. `run.log` has no permission error either.
- -> Pilot reports now keep Harbor's job folders (#254), and they stay private like the rest of `reports/`. The next
  one-skill run shows the grader's own error.

## E16 — live pilot run 12: the grader's tests are hidden by gVisor's rootfs overlay (2026-11-26 to 2026-11-27, #121, #262)
- Setup as E15, with Harbor's job folders kept (#254). Run 12 launched the skill's three repeats where one was meant
  (`pilot/skills.tsv` lists it 3 times). Enes stopped it during repeat 2. That led to smoke runs (#257) and a clean stop
  (#259). Repeat 1 ended like run 11: no trial got a reward, and the run is recorded `failed`, with no score.
- **The grader never found its tests.** A kept trial's `verifier/test-stdout.txt` holds one line:
  `bash: line 1: /tests/test.sh: No such file or directory`.
- **Cause, reproduced on the host with no model spend.** runsc (release-20261109.0) runs with `overlay2=root:self`.
  When a folder is made from inside the sandbox (`docker exec mkdir -p /tests`), a later `docker cp` into it is
  hidden: it lands beneath the sandbox's own layer, so `/tests` looks empty from inside. Copied into a folder the
  sandbox hasn't made, the file is visible. Harbor creates its mount targets with exec, then uploads the tests with
  `docker compose cp`. Agent setup copies into fresh paths, which is why the agent worked. Bind mounts such as `/logs`
  aren't affected (`file-access-mounts=shared`).
- -> The socket proxy refuses `PUT /containers/{id}/archive` (#262; option B, Enes's choice over a second runsc runtime
  with other overlay flags). Harbor's `upload_dir` and `upload_file` then fall back to `exec` + `tar -xf -` inside
  the container, which the sandbox sees. Nothing on the daemon or in runsc changed. The next step is one smoke run.

## E17 — first graded smoke run: the skill never activated, and the record said failed (2026-11-27, #121, #265)
- Setup as E16, on main `52ab0df`, with the socket proxy refusing `docker cp` into trial containers (#262). One smoke
  run of `obra/superpowers` systematic-debugging on its first QuixBugs case (`find_first_in_sorted`), both arms.
- **Grading works.** Both trials' verifiers ran their tests, so Harbor's tar fallback works through the proxy and
  under runsc. In both arms the agent fixed the bug (1/1). SkillEvaluator's quality scores were 0.68 with the skill
  and 1.00 without, but its verdict was **inconclusive: the skill never activated** in the with-skill trial. Those
  arm scores are diagnostic only, and no lift is shown or derived from them.
- **The record misread it.** SkillEvaluator writes no `lift.json` for a never-activated skill, and `live_pilot`
  mapped any missing `lift.json` to `failed`. Reading the code also showed that `read_lift` looked one folder too
  shallow (`*/*/lift.json`). SkillEvaluator writes `<skill>/<run>/<agent>/lift.json` under `--output`, so even a
  completed pilot run would have been recorded `failed`. No pilot run had completed yet, so no record was affected
  beyond this one.
- -> `read_lift` reads the real layout, and a run SkillEvaluator calls never-activated, with both arms succeeded, is
  recorded `inconclusive` with no score (#265). For the pilot, whether the agent loads a skill at all is the first
  thing a smoke run now shows, before any full run spends budget on it.

## E18 — smoke runs of the other nine pilot skills (2026-11-27, #121, #268)
- Setup as E17, on main `5362a24`. There was one smoke run per skill, in turn, each on its first case with both arms,
  and all with open egress. No record has a score.
- **The 7 skills that run on their own cases never started.** pdf, xlsx, code-review-and-quality,
  requesting-code-review, frontend-design, react-best-practices and frontend-ui-engineering ship no `evals/`. The
  runner called `skillevaluator tier3 evaluate` without `--autopilot`, so SkillEvaluator wrote no starter case and
  stopped at configuration ("No evaluator source directory found"). Each took under 10 s, with no model call, and
  was recorded `failed`. ADR-0006 and METHODOLOGY already promised a starter case, and the runner didn't ask for it.
- **test-driven-development** was graded and recorded `inconclusive`: in SkillEvaluator's words, the skill never
  activated. So far that's 2 of the 2 QuixBugs skills graded, systematic-debugging included (E17). Whether the skill
  reaches the agent's container is being checked before any reading of it.
- **debugging-and-error-recovery** failed. The with-skill agent exited with EPIPE (a broken pipe), as 2 of run 11's
  trials did (E15), and the baseline hit SkillEvaluator's 300 s agent timeout.
- -> The runner now always passes `--autopilot`, which reuses an existing source unchanged (#268). A skill without
  cases runs on SkillEvaluator's one model-written starter case, and METHODOLOGY says how that reads. It costs one
  extra model call per such skill.

## E19 — the never-activated skill was installed and offered: the agent didn't call it (2026-11-27, #121)
- Read-only check of opencode's own log (`opencode.log`) in all 26 QuixBugs systematic-debugging trials so far: three
  pilot runs (two on 2026-11-26, plus E17's), 13 with the skill and 13 without. No run, no spend.
- **The skill reached the agent.** In every with-skill trial, opencode loaded `systematic-debugging` at startup: it
  found the same SKILL.md in `/root/.claude/skills`, `/root/.config/opencode/skills` and `/root/.agents/skills`, and
  warned about the duplicates (harmless; it keeps the first). Harbor moves only opencode's data and state folders,
  not its config folder, so the install path is the one opencode reads.
- **The baseline stayed clean.** None of the 13 baseline trials logged any skill.
- **The agent never used it.** In E17's with-skill trial, the one whose tool calls were read, the agent
  (nemotron-3.5-super through the gateway) called only `bash`, `read`, `edit` and `write`, never opencode's `skill`
  tool.
- The log shows the skill was discovered, not the exact tool list the model was sent. The test-driven-development
  trials (E18) weren't in this read.
- -> For systematic-debugging, "never activated" is how that agent and model used the skill, not a pipeline bug.
  No code change. The
  run stays `inconclusive` with no score (E17), and METHODOLOGY now says what that status means.

## E20 — starter-case smoke runs of the seven own-case skills (2026-11-28, #121, #272)
- On main `5f6c0fd`, with `--autopilot` (#268). One smoke run per skill: pdf, xlsx, code-review-and-quality,
  requesting-code-review, frontend-design, react-best-practices and frontend-ui-engineering. Each ran on
  SkillEvaluator's one starter case, with both arms and open egress. The case was written by
  nemotron-3.5-super-vl-120b-a12b in 7 to 10 s. The whole series took about 50 minutes, and no record has a score.
- **The starter path works.** Every skill got its case and reached the agent step.
- **3 skills never activated** (pdf, xlsx and code-review-and-quality). They were recorded `inconclusive`, as E17
  says. Their installs haven't been checked the way E19 checked systematic-debugging's.
- **3 finished with a lift, and all 3 were recorded `failed` ("execution_status None")** (requesting-code-review,
  frontend-design and react-best-practices). `read_lift` took the execution status and overall from where
  SkillEvaluator doesn't write them. `lift.json` has no execution status, and its overall sits at the top level, not
  under `lift`. The test fixtures had invented that shape, so even a full run would never have been recorded
  `completed`. No published result was affected: smoke runs are never reported.
- What the finished runs show, as smoke checks only (no lift is read from a smoke run):
  - In frontend-design and react-best-practices, both arms passed the one case. SkillEvaluator notes that such an
    eval can't separate the arms.
  - requesting-code-review's starter case pointed at code the workspace didn't contain. The with-skill agent asked
    for it, which is a weakness of that model-written case.
- **frontend-ui-engineering failed.** Both arms' agents hit the 300 s agent timeout, so neither was scored (0/2), as
  happened to the baseline of debugging-and-error-recovery (E18).
  - **Correction (2026-11-29):** this line first said only the with-skill arm timed out (#275).
- -> `read_lift` now takes each arm's status from its own `summary.json` (succeeded only if both are) and the overall
  from the top of `lift.json`, and the fixtures use SkillEvaluator's real shapes (#272).

## E21 — the EPIPE agent failures are opencode crashing after the agent's final step (2026-11-29, #271, #278)
- Three read-only checks of kept reports on the host: Harbor's `exception.txt` files, and one trial's full agent
  output (`agent/opencode.txt`). No run, no spend.
- The one kept crash on the current model is debugging-and-error-recovery's with-skill smoke trial from 2026-11-27
  (E18). Harbor raised `NonZeroAgentExitCodeError` (exit 1) from `opencode run … 2>&1 | stdbuf -oL tee …`. The agent
  output shows an unhandled `error: EPIPE: broken pipe, write` from opencode 1.19.6's runtime (`emitError`,
  `internal:streams/destroy`). After it, the agent checked its own fix, gave its final answer and ended with
  `step_finish`, `reason: stop`. Only then did the command return 1.
- `tee` kept receiving output after the error, so the broken pipe was inside opencode, not Harbor's `| tee`.
  opencode's own log has no line for it.
- Run 11's two EPIPE trials (E15) predate kept job folders (#254), so their agent output is gone.
- -> Such a trial stays `failed`, with no score and no retry, because retrying would change how repeats count. When
  every errored trial in a run is this crash, the record's reason says the harness crashed after the agent's final
  step (#278).

## E22 — the first full pilot run: 4 completed, 7 inconclusive, 5 failed (2026-11-30, #121, #280)
- Main `503e4a1`, on nvidia/nemotron-3.5-super-vl-120b-a12b through the gateway, with opencode under gVisor and open
  egress. One smoke run (requesting-code-review) finished `completed`, so the full set ran straight after it, as the
  runbook asks: 16 runs, 82 trials, in about 3.6 h. Gateway totals for the smoke and the 16 runs: 786 requests,
  4,565,376 prompt and 655,376 completion tokens, with 0 unmetered and 0 refused.
- Each record, as written. Scores are SkillEvaluator's overall quality (0-1), with skill and without, and the
  difference.

  | Skill | Cases | Runs | Status | With / without / lift |
  | --- | --- | --- | --- | --- |
  | systematic-debugging | QuixBugs (6) | 3 | `failed` ×3 | — |
  | debugging-and-error-recovery | QuixBugs (6) | 1 | `failed` | — |
  | test-driven-development | QuixBugs (6) | 1 | `failed` | — |
  | pdf | starter (1) | 1 | `inconclusive` (never activated) | — |
  | xlsx | starter (1) | 1 | `inconclusive` (never activated) | — |
  | code-review-and-quality | starter (1) | 3 | `inconclusive` ×3 (never activated) | — |
  | requesting-code-review | starter (1) | 1 | `completed` | 0.62 / 0.58 / +0.04 |
  | frontend-design | starter (1) | 3 | `completed`, then `inconclusive` ×2 (never activated) | 0.96 / 0.96 / 0.00 (run 1) |
  | react-best-practices | starter (1) | 1 | `completed` | 1.00 / 0.96 / +0.04 |
  | frontend-ui-engineering | starter (1) | 1 | `completed` | 0.96 / 0.92 / +0.04 |

- **testing-debugging, the one comparable category, produced no result.** 10 trials across 4 of its 5 runs matched
  opencode's EPIPE crash after the agent's final step, and their records say so (#278). The fifth run had two more
  agent exits of the same form, which weren't checked, plus one trial whose opencode install from npm failed. One
  errored trial voids the run's lift, so a 12-trial QuixBugs run almost never completes at this crash rate.
- **Harbor installs `opencode-ai@latest` in every trial**, so the agent version wasn't pinned, and our record doesn't
  state it (#281).
- **Whether the agent used the skill varied.** frontend-design activated in run 1 but not in runs 2 and 3. It
  activated on 2026-11-28 (E20), but not in a separate one-skill smoke run on `503e4a1` at 08:09 UTC on 2026-11-30,
  before the pilot. That run is recorded `inconclusive` (never activated), and used 11 requests, 23,554 prompt and
  11,815 completion tokens. The starter case is written afresh for every run, so each repeat is on a different case.
- **The 4 completed results each rest on one model-written starter case, with open egress.** Read them as smoke-sized
  checks that the skill didn't hurt on that case. They aren't measures of what it adds. Each lift (+0.04 three times, 0
  once) comes from one case and one completed run, so there's nothing to measure its spread against.
- -> No pipeline change. The pilot's status is recorded in METHODOLOGY. Next: pin opencode to a version without the
  crash, and record it (#281), before testing-debugging runs again.

## E23 — the pilot moves to SkillEvaluator v1.3.1 (2026-12-01, #281)
- Enes chose to upgrade SkillEvaluator rather than patch Harbor's opencode agent. Upstream fixed both halves of #281
  after our pin `d136a59` (0.8.0). NVIDIA/SkillEvaluator#763 (in v1.0.1 and later) writes `"snapshot": false` into
  its opencode config. Its cause matches E21: Harbor sets `OPENCODE_FAKE_VCS=git`, `/workspace` has no `.git`, and
  `git check-ignore --stdin` exits before opencode finishes writing to it. NVIDIA/SkillEvaluator#558 pins opencode at
  1.19.5 and passes that version to Harbor's agent, so no trial installs `@latest`.
- Checked locally at v1.3.1 (`1b2782b7`, Harbor 0.27.0), with no live run. Our gVisor mode gets both fixes. Its
  backend spec names SkillEvaluator's gateway opencode wrapper (`gvisor_env`, since #240), which inherits the snapshot
  setting, and the version pin applies to every mode but local. A new test renders the trial's `opencode.json` through
  that wrapper: `"snapshot": false` at v1.3.1, absent at `d136a59`. The gVisor plug-in's tests pass on Harbor 0.27
  (22). The CLI flags the pilot passes, the results layout `read_lift` reads, the QuixBugs set and its grader
  contract are unchanged.
- The generated trial Dockerfiles changed: 4 new shapes, with `procps` added to the apt line and a stricter verifier
  import check. The trial base image follows them. `scripts/gvisor_dockerfiles.py` had accepted the new template
  against a base image without `procps`. It now refuses any apt or pip difference between the two.
- Grading changed as well. The `accuracy` and `goal_accuracy` judges now see the end of a tool result over 1,500
  characters, not only its start (SkillEvaluator's changelog). The final lines of a long test run now reach the judge.
- -> The pilot is repinned, and each record lists the agent versions Harbor detected (`agent_versions`). E22's scores
  came from 0.8.0 and aren't compared with v1.3.1's. Whether the crash is gone is still unknown: that takes one smoke
  run on QuixBugs after the host is moved.

## E24 — the catalog re-scanned with SkillEvaluator v1.3.1 (2026-12-01, #284)
- **Why:** Enes asked on 2026-12-01 to upgrade SkillEvaluator everywhere. The live pilot moved in E23. The Tier 1 pin
  moves from `skillevaluator-tier1@sha256:fbff256d…` (v1.0.1) to `@sha256:8dc128ce…`, the digest upstream's v1.3.1
  bundle pins (`ci/bundles/1.3.1/release.json` and `skill-checks.yml` at tag `v1.3.1`). The image reports `1.3.1`.
- **How:** CI's `catalog-rescan` job, run 46631137752, with the E11 method. It took each skill's newest record (166),
  checked it out at its recorded commit, confirmed the folder digest, and scanned it with no network, read-only.
  $0, no model calls. All 166 completed. The new records are appended, and the E13 ones stay as history.
- **Structural scores: unchanged for all 166.** Same score, grade and dimension scores, so no rank moves. Upstream's
  Tier 1 changes between the two versions (bounded YAML parsing, no quality penalty for skills written in Russian or
  Chinese, scans kept inside the skill folder) don't touch any catalog skill's quality score.
- **Security Scan:** SkillSpector is 2.13.7 (was 2.13.4). Skills with a partial scan fall from 80 to 59, nearly all of
  them SkillSpector (80 → 58). The Security Scan status changes for 23 skills:
  - 16 go `incomplete` → `passed`, 11 of them in NVIDIA/skills.
  - 2 go `failed` → `passed`: decision-logger and workers-best-practices lose their high findings, and the latter's
    SkillSpector scan now completes.
  - 2 go `failed` → `incomplete`: deepstream-generate-pipeline and api-and-interface-design lose their high findings,
    but the SkillSpector scan stays partial.
  - 2 go `incomplete` → `failed`: taste-skill (still partial, now with 45 high and 3 medium findings) and openai's
    sentry (1 high).
  - 1 goes `passed` → `incomplete`: anthropics' web-artifacts-builder (SkillSpector partial).
- **Code Risk Analysis:** 1 skill goes `passed` → `failed`: alchaincyf/nuwa-skill, with 2 medium findings.
- **Counts:** the distinct security counts behind the board's security pill change for 37 skills, and the severity
  counts over every check's findings (`severity_counts`) for 57.
- **Overall status:** it changes for 18 skills, 14 of them to `passed` (13 from `incomplete`, 1 from `failed`). The
  board shows each check's status, not the overall one.
- -> The board's ranking is unchanged. Read the security pills against the new image: a check that went `incomplete`
  → `passed` now has a full scan behind it. Each result names its engine.

## E25 — the first v1.3.1 smoke runs never reached a trial (2026-12-01, #121, #288, #290)
- On the host after the move to v1.3.1 (E23), with one smoke run of systematic-debugging on its first QuixBugs case,
  both arms, and open egress. Neither attempt reached a trial, and neither made a model call (0 gateway requests).
- **12:28 UTC, recorded `unsupported`.** Step 5 had stopped before checking out the new pin (#285), so
  `/opt/skillevaluator` was still 0.8.0 while `/opt/evalskills` expected v1.3.1. The proxy refused 0.8.0's
  Dockerfile, which isn't on the v1.3.1 allowlist. The reason blamed the skill, while the cause was the host. -> The
  pilot now stops before any token when the evaluator's commit or version isn't the pin (#288).
- **13:26 UTC, recorded `failed`** ("no lift.json"), on the right pin. SkillEvaluator stopped at environment
  preflight: Harbor 0.27 calls `preflight(kwargs=...)`, and our gVisor environment's override took no arguments. E23's
  check ran the plug-in's tests, which call `preflight()` directly, so they passed. -> The override takes and passes
  on `kwargs`, and a test runs SkillEvaluator's own preflight path for the gVisor backend (#290).
- **13:46 UTC, recorded `failed`** ("no lift.json"), with #290 in. Both trials ran, and the record lists opencode
  `1.19.5`: 15 gateway requests, 95,003 prompt and 7,313 completion tokens. The baseline hit the 300 s agent timeout.
  The with-skill agent finished, and its trial ended in `RewardFileNotFoundError`, with empty `agent/` and `verifier/`
  folders on the host. Harbor 0.25 made the bind mounts of a trial's log folders opt-in (`auto_mounting`), and
  SkillEvaluator doesn't let an operator set it. Without them, Harbor copies `/logs` out with `docker cp`, which can't
  see what the sandbox wrote under runsc's overlay (E16, the other way round). -> The gVisor environment turns the
  mounts back on, as ADR-0003 and the 0.8.0 runs had them (#292).
- **2026-12-02 10:37 UTC, recorded `failed`** ("no lift.json"), with #293 in. The logs reached the host. Both arms
  hit the 300 s agent timeout, and Harbor stopped their containers before grading. In the with-skill trial, one model
  call spent 170 s reasoning about the one-line fix: it found the right line and hadn't written the file when time
  ran out. 6 gateway requests, 32,771 prompt and 8,719 completion tokens. -> The step timeouts are a run setting,
  `TIER3_TIMEOUT_MULTIPLIER`, and each record states it (#294).
- **2026-12-02 15:30 UTC, recorded `inconclusive`**, on main `2d53ab4` with `TIER3_TIMEOUT_MULTIPLIER=2` (the agent
  had 600 s). This was the first v1.3.1 run graded end to end: both arms finished and were graded. SkillEvaluator's
  verdict was that the skill never activated, the same as on 0.8.0 (E17), so there's no lift and no score. The record
  lists opencode `1.19.5` and a multiplier of 2.0. It made 20 gateway requests (128,117 prompt and 22,166 completion
  tokens) and ran 753 s.
- Five trials on opencode 1.19.5 ended without the crash after the agent's final step (#271): three finished and two
  timed out. Five trials don't show the crash is gone. No record has a score.

## E26 — the first full v1.3.1 pilot run: 4 completed, 7 inconclusive, 5 failed (2026-12-03, #121, #298)
- On the host's code at `2d53ab4` (main `ec7edb2` adds only E25's last lines), SkillEvaluator v1.3.1 (`1b2782b7`),
  nvidia/nemotron-3.5-super-vl-120b-a12b through the gateway, opencode under gVisor, open egress, and
  `TIER3_TIMEOUT_MULTIPLIER=2` (the agent had 600 s). Every record lists opencode `1.19.5` and a multiplier of 2.0.
- A smoke run of requesting-code-review (08:28 UTC) finished `completed`:
  26 gateway requests, 165,309 prompt and 20,662 completion tokens, 688 s. So the full set ran after it, as the
  runbook asks: 16 runs, 82 trials, in about 3.4 h. Gateway totals for the smoke and the 16 runs: 800 requests,
  5,053,248 prompt and 707,813 completion tokens, with 0 unmetered and 0 refused.
- Each record, as written. Scores are SkillEvaluator's overall quality (0-1), with skill and without, and the
  difference, rounded to 2 places. Each lift is computed from the unrounded scores, so it can differ from the
  rounded with minus without by 0.01.

  | Skill | Cases | Runs | Status | With / without / lift |
  | --- | --- | --- | --- | --- |
  | systematic-debugging | QuixBugs (6) | 3 | `inconclusive` (never activated), then `failed` ×2 | — |
  | debugging-and-error-recovery | QuixBugs (6) | 1 | `failed` | — |
  | test-driven-development | QuixBugs (6) | 1 | `inconclusive` (never activated) | — |
  | pdf | starter (1) | 1 | `inconclusive` (never activated) | — |
  | xlsx | starter (1) | 1 | `failed` | — |
  | code-review-and-quality | starter (1) | 3 | `completed`, `inconclusive` (never activated), `completed` | 0.94 / 0.44 / +0.50 (run 1); 0.64 / 0.58 / +0.07 (run 3) |
  | requesting-code-review | starter (1) | 1 | `completed` | 0.51 / 0.38 / +0.13 |
  | frontend-design | starter (1) | 3 | `completed`, then `inconclusive` ×2 (never activated) | 0.96 / 0.68 / +0.28 (run 1) |
  | react-best-practices | starter (1) | 1 | `inconclusive` (never activated) | — |
  | frontend-ui-engineering | starter (1) | 1 | `failed` | — |

- **No trial crashed with opencode's EPIPE after the agent's final step** (#271). No record names it, and the failed
  runs' logs don't mention it. On 0.8.0 it voided 4 of the 5 QuixBugs runs (E22).
- **Why the 5 runs failed** (each record's reason is "no lift.json"; the cause is in its report):
  - systematic-debugging runs 2 and 3: on one case each, SkillEvaluator's accuracy judge ran out of its time budget
    ("LLM judge time budget exhausted"), so that attempt had no score and SkillEvaluator failed the run.
  - debugging-and-error-recovery: one baseline trial hit the 600 s agent timeout.
  - xlsx: the with-skill trial hit the 600 s agent timeout.
  - frontend-ui-engineering: both trials hit the 600 s agent timeout.
- **testing-debugging, the one comparable category, still has no result.** In all 5 QuixBugs runs, SkillEvaluator's
  verdict is that the agent never used the skill: 2 runs are recorded `inconclusive` for it, and the 3 failed runs'
  reports say the same of their graded cases. With this agent and model, the QuixBugs prompts don't lead it to call
  any of the three skills (E19 checked one of them was installed and offered).
- **The starter repeats spread widely.** code-review-and-quality's two completed runs gave +0.50 and +0.07, each on a
  different model-written case. As in E22, each completed result is one case in one run, with open egress: a
  smoke-sized check on that case, not a measure of what the skill adds. These v1.3.1 results aren't compared with
  E22's 0.8.0 ones.
- -> No pipeline change. The pilot's status is updated in METHODOLOGY. SkillEvaluator's judge time budget isn't a run
  setting; it cut the grading of 2 of the 82 trials, and making it one would be its own issue.

## E27 — the pilot on Claude Sonnet 5.5: 60 completed, 12 inconclusive, 20 failed, $60.89 (2026-12-05, #304)
- On the host's code at `ad08d48`, SkillEvaluator v1.3.1 (`1b2782b7`), `claude-sonnet-5-5` as agent and judge through
  the gateway on Anthropic's OpenAI-compatible API (ADR-0007, amended 2026-12-04), opencode `1.19.5` under gVisor,
  open egress, `TIER3_TIMEOUT_MULTIPLIER=2` (the agent had 600 s) and `TIER3_JUDGE_BUDGET_SEC=360`. The plan is
  `pilot/claude.tsv`: the three QuixBugs skills 4 runs each, four starter skills 20 runs each. These results are
  never compared or merged with E22-E26's on Nemotron.
- A smoke run of requesting-code-review (2026-12-04 22:36 UTC) finished `completed` in 244 s: 20 requests, 146,976
  prompt and 5,033 completion tokens, 0 unmetered. At list price ($2/$10 per MTok) that's $0.34 (146,976 × $2/M +
  5,033 × $10/M). So the 92 runs followed from 22:48 UTC, in 10.7 h of run time.
  Gateway totals for the 92: 2,536 requests, 20,573,394 prompt and 1,521,755 completion tokens, 0 unmetered and
  0 refused. `cost_usd` stays null in each record (#304); the cost is read off the Anthropic Console.
- **Cost: $60.89 on the Console**, the smoke included (Dec 4: $8.22, Dec 5: $52.67, all workspaces), under the
  $100 limit. The daily split doesn't separate the smoke from the runs that followed it on Dec 4. The Console's token
  counts for the two days, 21,082,895 input and 1,872,652 output, come to exactly $60.89 at list price, so no
  caching discount applied.
- **The gateway undercounts output.** For the smoke and the 92 runs together it counted 20,720,370 prompt and
  1,526,788 completion tokens. Input is within 2% of the Console's, but the Console billed 345,864 more output
  tokens (23% more than the gateway counted), most likely Sonnet 5.5's thinking tokens, which the OpenAI-compatible
  usage chunk doesn't seem to report. So the gateway's per-run token cap bounds less than the billed spend on this
  model, and the provider's spend limit is the cap that holds. #308 tracks it.
- Per skill. Scores are SkillEvaluator's overall quality (0-1), means over the completed runs, rounded to 2 places;
  the lift's spread and interval to 3. The lift is the mean of the per-run lifts, computed from unrounded scores, so
  it can differ from the rounded with minus without by 0.01 (react-best-practices: 0.95 − 0.90, lift +0.06). Each
  starter run is one case SkillEvaluator's autopilot wrote afresh from the SKILL.md, scored once per arm, so
  the 20 runs are 20 different cases (METHODOLOGY). The interval is a t-interval on the 20 per-run lifts.

  | Skill | Cases | Runs | Status | With / without / lift | Lift sd, 95% interval |
  | --- | --- | --- | --- | --- | --- |
  | systematic-debugging | QuixBugs (6) | 4 | `inconclusive` ×4 (never activated) | — | — |
  | debugging-and-error-recovery | QuixBugs (6) | 4 | `inconclusive` ×4 (never activated) | — | — |
  | test-driven-development | QuixBugs (6) | 4 | `inconclusive` ×4 (never activated) | — | — |
  | code-review-and-quality | starter (1 per run) | 20 | `completed` ×20 | 0.78 / 0.55 / +0.23 | 0.146, [+0.162, +0.298] |
  | requesting-code-review | starter (1 per run) | 20 | `completed` ×20 | 0.43 / 0.38 / +0.05 | 0.105, [+0.004, +0.102] |
  | frontend-design | starter (1 per run) | 20 | `failed` ×20 | — | — |
  | react-best-practices | starter (1 per run) | 20 | `completed` ×20 | 0.95 / 0.90 / +0.06 | 0.141, [−0.009, +0.123] |

- **The scores take few distinct values.** code-review-and-quality scored 0.78 with the skill in all 20 runs, and
  0.44 without in 12 of them; its lift is +0.33 in 12 runs and 0 in 5. requesting-code-review scored 0.38 without
  the skill in 19 runs, and its lift is 0 in 11. react-best-practices scored 1.00 in both arms in 12 runs, so it sits
  at the ceiling and its lift can't show much. With one case and one attempt per arm, a run's score moves in large
  steps, and an interval over 20 of them describes those steps, not a smooth distribution.
- **What the three intervals say, and don't.** code-review-and-quality's lift is above zero on Sonnet 5.5's own cases
  for it. requesting-code-review's interval only just excludes zero, and react-best-practices' includes it. Each
  reads as "on 20 cases Sonnet 5.5 wrote from this SKILL.md, graded by Sonnet 5.5, with open egress", which is
  narrower than "what this skill adds": the case writer, the agent and the judge are one model, the skill's author
  can steer its cases (METHODOLOGY), and open egress makes each lift an upper bound. No result is comparable across
  skills.
- **frontend-design failed all 20 runs**, each record's reason "no lift.json (exit 1)". In the one report read, the
  without-skill trial finished and the with-skill trial hit the 600 s agent timeout ("Agent execution timed out after
  600.0 seconds"), so SkillEvaluator had no with-skill score and failed the run. 19 of the 20 runs' logs name the
  agent timeout (`AgentTimeoutError`); the 20th's cause wasn't read. The runs keep `failed` and no score.
- **The QuixBugs prompts never led Sonnet 5.5 to use a skill either.** All 12 runs are `inconclusive`:
  SkillEvaluator's verdict is that the agent never activated the skill. Nemotron did the same in E26. With either
  model, the testing-debugging shared task set has produced no comparable score.
- -> No pipeline change in this PR. METHODOLOGY's Claude and QuixBugs paragraphs say what this run showed. The
  gateway's output undercount is #308.
