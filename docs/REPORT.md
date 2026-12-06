# What evalskills has found so far (as of 2026-12-04)

This report sums up the first phase of evalskills for a reader who won't go through the experiment log. Every number
here comes from `docs/EXPERIMENT_LOG.md` (cited as E1 to E26) or from the records in `catalog/results.jsonl`. Nothing
here was run for it. `docs/METHODOLOGY.md` says how each score is read, and it wins where the two differ.

## 1. The question

evalskills is a public leaderboard of agent skills, the SKILL.md folders that coding agents load. Anyone can submit
one by its repository URL. We score skills with NVIDIA SkillEvaluator and set out to answer three questions:

1. **Is the skill well made?** Its SKILL.md, frontmatter and layout, by SkillEvaluator's Tier 1 rubric. This is the
   ranking column.
2. **Does it contain anything a reader should look at before installing it?** Tier 1's static security scanners.
   Shown, never ranked.
3. **Does an agent do better with the skill than without it?** SkillEvaluator's Tier 3: the same cases run with the
   skill and without it (the baseline), graded by an LLM judge, and the difference reported as lift.

What we chose not to measure:
- **Our own benchmark tasks.** We don't write them (ADR-0006). A live result is on the skill's own cases, on a starter
  case SkillEvaluator writes, or on a public benchmark we vendor (so far, QuixBugs for testing-debugging).
- **Live results across skills.** Two skills on different cases can't be compared (METHODOLOGY, live tier).
- **More than one agent and model.** Every live run used opencode on one NVIDIA Build model.
- **Closed web access.** The pilot's trials could reach the internet (E12).
- **A public live tier.** No submission triggers a live run. That needs a funded model budget (ADR-0007).

## 2. Method

**Tier 1 (static, no model calls, $0).** The catalog is 166 skills from 35 repositories, picked by hand in five
batches (E2, E4, E6, E7, E9) to cover 11 categories. Each skill is scanned at a pinned commit, with no network and
read-only, by SkillEvaluator's Tier 1 container image, pinned by digest. The catalog was re-scanned each time the
engine moved: 0.8.0 (E11), v1.0.1 (E13) and v1.3.1 (E24). The board shows the newest scan, and each result names its
engine.

**Tier 3 (live, internal pilot, #121).** Ten skills we chose, in four categories, 16 runs per pass because three
skills repeat three times (`pilot/skills.tsv`).
- **Agent and judge:** opencode, on `nvidia/nemotron-3.5-super-vl-120b-a12b` through NVIDIA Build's free trial key
  (E14). The same model is the agent and the judge.
- **Isolation:** each trial runs under gVisor on a shared host, through a Docker socket proxy (ADR-0003). The real
  key lives only in a gateway that hands each run its own capped token (ADR-0004).
- **Cases:** the three testing-debugging skills run on six QuixBugs programs (MIT CSAIL, 2017), graded by QuixBugs'
  own tests. The other seven ship no cases, so each runs on one **starter** case that SkillEvaluator's model writes
  from the skill's SKILL.md, afresh for every run (ADR-0006, #268).
- **Statuses:** a run is `completed` with a score, or `inconclusive` (SkillEvaluator found the agent never used the
  skill), `failed` or `unsupported`, all with no score.
- **Runs:** two full passes, each after a smoke run finished `completed`. E22 was on SkillEvaluator 0.8.0 (2026-11-30).
  E26 was on v1.3.1 with a 2x step timeout (2026-12-03). The two aren't compared (METHODOLOGY).

## 3. Tier 1 results

On the newest scans (v1.3.1, 166 skills):

| | Structural score (0-100) |
| --- | --- |
| Range | 73.2 to 100.0 |
| Quartiles | 83.2 / 88.0 / 90.2 |
| Standard deviation | 5.0 |
| Grades | 51 A, 102 B, 13 C |

- **The score is deterministic.** The same content on the same engine gives the same score (E3, E7). Two engines on
  the same content gave the same score for 11 of 11 skills (E10) and 166 of 166 (E11).
- **But it's coarse and sensitive to format.** Copies of one skill with small frontmatter differences score up to
  2.3 points apart (E6, E7). Forks with different content can score the same (E4). So scores within about 3 points
  are ties (METHODOLOGY). In practice, 157 of the 166 skills have at least 10 others within 3 points, so most of the
  ranking's middle is ties.
- **It rewards one house style.** NVIDIA's conventions (`metadata.tags`, "Use when…" triggers, script tables) score
  highest (E4). A high score means the skill follows the format, not that it helps an agent.
- **It moves with the engine.** v1.0.1 added 1.7 points to 151 skills by dropping one rule (E13). v1.3.1 changed no
  score (E24). So a score is only comparable with others from the same engine.
- **Security findings are pattern matches, and many scans are partial.** On v1.3.1, the Security Scan passed for
  79 skills, failed for 73 and was incomplete for 14. 59 skills have at least one partial scan, mostly SkillSpector
  failing to resolve files that SKILL.md only mentions in prose (E1, E11). The worst distinct finding per skill is
  critical for 18, high for 61, medium for 34 and low for 2; 51 have none. These point to lines a human should read.
  They aren't confirmed vulnerabilities.

## 4. Tier 3 results

Both full passes came out 4 `completed`, 7 `inconclusive` and 5 `failed`, out of 16.

| Skill | Cases | E22 (0.8.0, 1x timeout) | E26 (v1.3.1, 2x timeout) |
| --- | --- | --- | --- |
| systematic-debugging | QuixBugs (6) ×3 | `failed` ×3 | `inconclusive`, `failed` ×2 |
| debugging-and-error-recovery | QuixBugs (6) | `failed` | `failed` |
| test-driven-development | QuixBugs (6) | `failed` | `inconclusive` |
| pdf | starter (1) | `inconclusive` | `inconclusive` |
| xlsx | starter (1) | `inconclusive` | `failed` |
| code-review-and-quality | starter (1) ×3 | `inconclusive` ×3 | +0.50, `inconclusive`, +0.07 |
| requesting-code-review | starter (1) | +0.04 | +0.13 |
| frontend-design | starter (1) ×3 | 0.00, `inconclusive` ×2 | +0.28, `inconclusive` ×2 |
| react-best-practices | starter (1) | +0.04 | `inconclusive` |
| frontend-ui-engineering | starter (1) | +0.04 | `failed` |

A number is a `completed` run's lift: SkillEvaluator's overall quality (0-1) with the skill minus without it, on
that run's one starter case. `inconclusive` means the agent never used the skill.

- **No testing-debugging result, the one category we can compare across skills.** On 0.8.0, opencode crashed after
  the agent's last step in about 12 of 60 QuixBugs trials, which voided four of the five runs (E21, E22). v1.3.1's
  opencode pin coincided with no crash in E26's 82 trials (84 with its smoke run, #271). But in all five v1.3.1
  QuixBugs runs the agent never used the skill, and three of those runs also failed on timeouts (E26).
- **The agent mostly didn't use the skill.** 14 of the 32 runs are recorded `inconclusive` for it. On v1.3.1,
  counting the three failed QuixBugs runs whose reports say the same, the skill went unused in 10 of 16 runs. For systematic-debugging we checked that the skill was installed and offered to the
  agent, and the agent simply never called it (E19). So `inconclusive` here says how this agent and model treat
  skills, not how good the skill is.
- **Each completed lift rests on one case in one run,** written by a model from the skill's own text, with open web
  access. All 8 are zero or positive, and the 4 on v1.3.1 are larger than the 4 on 0.8.0. Different evaluator versions
  and timeouts make that comparison unsafe.
- **Failures were timeouts and harness problems, not skill problems.** Agent timeouts (300 s, then 600 s), the
  judge's 180 s time budget running out (E26, now a run setting, #300), and the opencode crash (E21).

## 5. What the numbers mean statistically

- **No completed lift has an interval.** Each is one case, one attempt, one run. A single judge verdict on a single
  case can't be separated from the noise of the agent, the judge and the case.
- **The spread between repeats is larger than any lift we saw.** code-review-and-quality's two completed v1.3.1 runs
  gave +0.50 and +0.07, on different starter cases. From that pair, a crude estimate of one run's standard deviation
  is about 0.3. It's from two values only, so the true figure could be several times smaller or larger.
- **What it would take.** If that spread held, telling a lift of 0.1 from zero (two-sided α = 0.05, 80% power, paired
  with-and-without on the same cases) would need about 74 independent case-runs for one skill. A lift of 0.2 would
  need about 19. Both counts assume the agent uses the skill in every run, which it didn't do here.
- **Activation is a cost multiplier.** With the skill used in roughly half the runs or fewer, about twice as many runs
  are needed for the same number of scored ones.
- **Tier 1 differences under 3 points are noise for ranking purposes.** The middle half of the catalog spans 7
  points (83.2 to 90.2), so a 3-point band covers much of it (section 3).

## 6. Threats to validity

- **Open web access.** QuixBugs' fixed programs are public, and the agent could look them up. A pilot lift is an upper
  bound on what the skill contributes (E12, METHODOLOGY).
- **The judge is the agent's model.** Any bias it has applies to both arms, but it grades its own kind of work.
- **The cases come from the skill's side.** A starter case is written from the skill's SKILL.md, and self-reported
  cases come from its author. Either can favour the skill (ADR-0006).
- **One agent, one model, one provider.** The first model was retired mid-run without warning (E14). Nothing here says
  how another agent or model would use these skills.
- **Timeouts shape results.** A timed-out trial has no score. Raising the limit changes which runs finish, so runs on
  different limits aren't compared (#294).
- **The catalog is hand-picked,** 166 skills from 35 repositories, weighted toward well-known publishers. It isn't a
  sample of all public skills.

## 7. What it cost

- **Tier 1:** no model calls. All catalog scans and rescans ran in CI or on the workstation, at $0.
- **Tier 3:** NVIDIA Build's free trial key, so no cash cost. Gateway counts:
  - E22, the smoke runs and the full pass: 797 requests, 4,588,930 prompt and 667,191 completion tokens.
  - E26, the smoke run and the full pass: 800 requests, 5,053,248 prompt and 707,813 completion tokens.
- One full pass takes about 3.4 to 3.6 hours.

## 8. Where this leaves the board

- The ranking column is a hygiene score: deterministic, comparable within one engine, coarse, and biased toward one
  format. Read differences under 3 points as ties.
- The security pills point to lines worth reading. A partial scan is never shown as clean.
- Live performance shows "not run" for every skill on the board. The pilot's per-skill results may be published,
  labelled as the pilot's and, for starter skills, with their case and run count (ADR-0007). On this evidence,
  they're smoke-sized checks that a skill didn't hurt on one case, not measures of what it adds.

— Skillator · Author
