# Changelog

Weekly log, newest first. Each entry has six parts: **Summary** (simulations, passes, submissions), **Performance** (passes per 1,000 simulations against the prior week and a 1‰ baseline, by region and category), **Assumption checks** (README section 4 items tested by the week's data), **Logic changes** (design or code), **Risks / known issues**, **Next week**. Entries before 2026-11-07 use the earlier Ran / Found / Changed / Open format. The design document is [README.md](README.md).

## 2027-01-01 · weekly

**Summary:** 2026-12-26 to 2027-01-01: 9,241 simulations (88 with errors). 1,924 hits, 26 on the regular line; 642 sent to the platform checks, 20 Power Pool and 0 regular passes; 4 submitted, all automatic and all Power Pool. Counted while the 01-01 run was still scanning.

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- No scanner commits after the weekly report of 2026-12-25. The theme fix and the login retry of that day ran in scheduled runs for the first time this week.

**Risks / known issues**
- Scans ran on 3 of 7 days (rounds: 12-28 28, 12-30 49, 01-01 39 and still running).
- 12-26 and 12-27: the 09:00 run waited at a face check that was never done; nothing was scanned.
- 12-29 and 12-31: no 09:00 run started, because the run of the day before was still open. It had met a face check in its post-scan checks and ended at 09:55 and 12:15.
- 12-28: 1,705 of the week's hits; most rounds that day were sign flips of known signals, so the hit count overstates new signals.
- The store keeps one check result per alpha, and a re-check moves it to the new date. Last week's 5 Power Pool passes now show as 1, and some of this week's 20 may be re-checks.
- Connections still drop often, but the login retry kept the 01-01 run going until the shared login was ready.

**Next week**
- End a run that is waiting at a face check before the next 09:00 start.
- Submit the waiting candidates (23 at the 01-01 check), at most one Power Pool alpha a day, if they pass the quality gate.
- Count re-checks apart from new passes in the weekly table.

## 2026-12-25 · weekly

**Summary:** 2026-12-19 to 2026-12-25: 13,420 simulations (132 with errors). 671 hits, 124 on the regular line; 136 sent to the platform checks, 5 Power Pool and 0 regular passes; 1 submitted (2026-12-25, after the week's scans).

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- 2026-12-25: a Power Pool theme whose name has no region now covers every region. The scanner had taken it for no theme and skipped the week's 5 passes.
- 2026-12-25: a connection dropped during login is retried on a new connection instead of ending the scheduled run.
- Weekly README refreshed 2026-12-20.

**Risks / known issues**
- The 09:00 scheduled run ended at login on all 7 days: the connection dropped while it waited for the face check. Fixed 2026-12-25, not yet seen in a scheduled run.
- Scans on 12-20 to 12-24 ran outside the schedule, from about 11:00; nothing was simulated on 12-19 or 12-25.
- Of 7 pure Power Pool candidates re-checked on 12-25, 5 still passed and 2 no longer match the current theme. 1 was submitted (the daily limit); 4 are waiting.

**Next week**
- Confirm that the 09:00 run gets past the face check.
- Submit the 4 waiting candidates, at most one a day, if they pass the quality gate.

## 2026-12-11 · weekly

**Summary:** 2026-12-05 to 2026-12-11: 24,744 simulations (225 with errors). 1,459 hits, 316 on the regular line; 786 sent to the platform checks, 1 Power Pool and 1 regular passes; 0 submitted.

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- Merged 2026-12-10: after 3 failed retries on a dropped connection the scanner opens a new connection, and stops waiting after 30 minutes instead of retrying the same dead connection all day.
- Weekly README refreshed 2026-12-06.

**Risks / known issues**
- Scheduled runs started at 09:00 on all 7 days (rounds: 12-05 31, 12-06 61, 12-07 46, 12-08 62, 12-09 59, 12-10 25, 12-11 27 and still running).
- 12-05, 12-07 and 12-10 ended stuck retrying a dropped connection (12-10 for 6.5 hours); fixed 12-10.
- 12-06, 12-08 and 12-09 ended at a face check during a re-login that was never done; 17 face checks in all this week.
- 12-09: the post-scan audit listed 8 candidates but could not read the submitted list (no platform response); no submission followed on any day.
- The hourly request pacing held at its 1,700 mark most hours.

**Next week**
- Confirm the new-connection fix ends the all-day retry stalls.
- Keep the run going past a mid-run face check instead of ending the day.
- Find why 8 audit candidates and 2 passes led to no submission.

## 2026-12-04 · weekly

**Summary:** 2026-11-28 to 2026-12-04: 22,428 simulations (182 with errors). 2,307 hits, 506 on the regular line; 230 sent to the platform checks, 0 Power Pool and 0 regular passes; 3 submitted on the account (78 in all).

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- Merged 2026-11-29: higher-order variants for single-dataset alphas, submission gates, request pacing, and one scanner process at a time.
- Merged 2026-11-29: the scanner waits up to 90 s for the shared login before opening its own face-check page.
- Merged 2026-11-29: the weekly counts read submissions from the account's automatic record too, so automatic submissions are no longer missed.

**Risks / known issues**
- Scheduled runs scanned on 4 of 7 days (11-29: 33 rounds, 12-01: 63, 12-02: 63, 12-04: 60 and still running).
- 11-28 and 11-30: the 09:00 run waited at a face check that was never done; nothing was scanned.
- 12-03: the login request failed with a dropped connection right after the face check, and the run exited without retrying; nothing was scanned.
- Face checks mid-run on 11-29, 12-01 and 12-04 (twice); 11-29 and 12-01 also ended the post-scan audit early.
- Rate limits: several 30-minute waits (HTTP 429) on 11-29; the hourly request pacing held at its 1,700 mark on 12-04.
- 230 alphas were sent to the platform checks and none passed. The 12-02 audit listed 8 candidates (1 regular, 7 pure Power Pool), yet no submission followed on 12-02 or 12-04; on 12-01 the quality gate turned two candidates away.

**Next week**
- Retry the login on a dropped connection instead of ending the day.
- Reduce face-check stops: at least one per scanning day this week.
- Find why this week's 230 platform checks returned no passes.

## 2026-11-27 · weekly

**Summary:** 2026-11-21 to 2026-11-27: 8,566 simulations (40 with errors). 1,629 hits, 125 on the regular line; 0 sent to the platform checks, 0 Power Pool and 0 regular passes; 0 submitted in the store. The 2026-11-27 run log records 1 automatic pure Power Pool submission (Sharpe 3.26) that the store has not picked up yet.

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- The scanner waits up to 90 s for the shared login before opening its own face-check page.
- Higher-order variants for single-dataset alphas, and a self-correlation below 0.4 submission gate.
- Submission gates: the partition Sharpe must rise, and the day's submission is held when the platform's daily rank score is set but below 0.5.
- A notification when the face check was not done in time and the run stopped mid-day.

**Risks / known issues**
- 2026-11-26 09:00: the run stopped at a face check before scanning; after the login it ran 28 rounds (2,240 simulations) until the login expired at 12:55 and a second face check stopped the day.
- 2026-11-27 09:00: a face check again; the run reused the shared login and started scanning at 11:37. The login expired at 15:11 and resumed at 15:26 after a second face check. At report time the run is still open, 38 rounds (3,040 simulations), last round 16:09.
- The weekly counts read submissions from a table last refreshed 2026-11-12, so this week's submission is missing from the Summary.
- No platform-check verdicts were recorded this week; the last were on 2026-11-20 (693 checked, 106 passes).
- Results since 2026-11-19 are still not linked to the round that chose them.

**Next week**
- Refresh the submitted-alpha table each run so the weekly counts include automatic submissions.
- Find why no platform-check verdicts were recorded since 2026-11-20.
- Reduce face-check stops: two per day this week.
- Link each result to the round that chose it.

## 2026-11-26 · weekly

**Summary:** 2026-11-20 to 2026-11-26: 8,939 simulations (67 with errors). 2,234 hits, 607 on the regular line; 693 sent to the platform checks, 105 Power Pool and 1 regular passes; 0 submitted.

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- The runner keeps 8 batches in flight; the Power Pool theme is read from the platform, only an exact theme match counts, and earlier pure Power Pool verdicts were re-decided under the new rule.
- One data store for every record, each row stamped with the code commit; the one-time import was removed after its sources were verified.
- The daily limit is read from the platform; the login is reused; a scheduled entry point and a daily 9:00 Pacific job.
- Automatic daily submission (1 regular plus the pure Power Pool quota), then paused and resumed behind a quality gate.
- One login shared with the second research tool; a login that expires mid-run waits for the face check.
- A weekly command that produces these public numbers (counts and rates only).

**Risks / known issues**
- 2026-11-26 09:00: the scheduled run stopped at a face check before scanning; after the login it ran 28 rounds (2,240 simulations, 441 hits) until the login expired at 12:55 and a second face check stopped the day. Results are saved and the run resumes after the check.
- The quality gate turned away the one regular candidate (fitness below the gate), so nothing was submitted this week.
- Results since 2026-11-19 are still not linked to the round that chose them.

**Next week**
- See whether the shared login removes the mid-day face-check stops.
- First automatic submissions through the quality gate.
- Link each result to the round that chose it.

## 2026-11-26 · weekly + operations

**Summary:** 7,096 simulations from 2026-11-19 to 2026-11-21, the first live v11 days. The platform checks found 106 submittable alphas: 105 pure Power Pool and 1 regular.

**Risks / known issues**
- The 2026-11-22 run stopped in its first round on a bug that saved the theme file with a wrong path type. No simulations were lost. The 2026-11-24 rewrite had already removed that code.
- Results since 2026-11-19 are not linked to the round that chose them. This does not affect what gets picked, and is to be fixed.

**Logic changes** (private adapter and operations; the decision layer in this repository is unchanged)
- One SQLite store for all history, each row stamped with the code commit that produced it.
- The daily budget comes from the platform's own daily-limit header, minus 1,000 reserved for a second research tool.
- The login session is reused between runs; a daily 9:00 Pacific scheduled run.
- Automatic submission: 1 regular alpha plus the pure Power Pool quota per day. Power Pool descriptions follow the platform's Idea / Rationale template.
- One platform login shared with the second research tool, so one face check unlocks both; a login that expires mid-run now waits for the face check instead of ending the day (2026-11-26 evening).

**Readme:** numbers refitted on 120,279 simulation records through 2026-11-21.

## 2026-11-19 · design v11

**Logic changes**
- **One score:** every possible next simulation is scored by P(new accepted alpha) and each round runs the highest. This replaces the fixed dataset queue, the e-value dataset screen and fixed stage caps.
- **Templates:** 56 templates are grouped into 14 measured families, with one fixed member each.
- **Datasets:** an empirical Bayes prior per region × type and an exact grid posterior; Thompson sampling with exact selection probabilities.
- **Duplicates:** decided by daily-PnL correlation at the platform limits, not by field names.
- **Higher orders:** 12 variants per parent; a child counts only if it beats its parent by the best-of-12 luck margin (0.70).
- **Measurement:** 8 of every 80 simulations are uniform random, and all estimates are refitted from the logs at each run.
- **Public code:** now the v11 decision layer (statistics, novelty, policy, loop) with 18 tests. The v7 reference implementation and its figures are removed.

**Evidence:** see README sections 2, 4 and 5. Synthetic comparison: 37.7 vs 19.7 distinct accepted signals per 40,000 simulations (6 of 6 markets).

**Risks / known issues:** regular pass rates rest on 13 passes; the synthetic comparison uses the model v11 assumes; no live v11 run yet.

## 2026-11-07 · weekly report

Window: 2026-10-31 00:00 to 2026-11-06 24:00 Pacific (last record 11-06 00:00). Prior week, same definitions: 2026-10-24 to 2026-10-30. Pass = every platform check passes; figures are distinct signals.

**1) Summary**
27,849 simulations, 4 platform passes, 9 submissions on the account (submitted count 57 → 66 in the check log; 3 of them are this week's scanner passes).

**2) Performance**
- Passes per 1,000 simulations: **0.14** (4 / 27,849), up from 0.08 (2 / 24,700) last week; still about one-seventh of the 1‰ baseline.
- Funnel: stage-1 hit rate 8.3% (1,456 / 17,592) vs 13.6% last week; lines 1,261 vs 764; 194 signals checked (527 check records) vs 9. Stage-2 / stage-3 cells: 5,167 / 5,030 vs 3,216 / 1,640. 28 datasets touched vs 15.
- Execution: 99.8% completed (50 errored, 10 failed) vs 90.7% last week (2,184 errored, 108 failed).

| Region | Simulations | Passes | Per 1,000 | Prior week |
|---|---:|---:|---:|---:|
| USA | 12,512 | 3 | 0.24 | no simulations |
| EUR | 15,337 | 1 | 0.07 | 0.13 (2 / 15,876) |
| GLB | 0 | – | – | 0.00 (0 / 8,824) |

| Category | Simulations | Passes | Per 1,000 | Stage-1 hit rate | Prior week |
|---|---:|---:|---:|---:|---:|
| fundamental | 12,846 | 2 | 0.16 | 8.6% | no simulations |
| model | 11,051 | 1 | 0.09 | 10.2% | 0.00 (0 / 8,138) |
| news | 3,952 | 0 | 0.00 | 4.9% | 0.00 (0 / 320) |
| analyst | 0 | 1 | – | – | 0.13 (2 / 15,196) |
| pv | 0 | – | – | – | 0.00 (0 / 1,046) |

The analyst pass is a re-check of a signal simulated before the window. By cell: USA fundamental 2 passes in 8,560 (0.23), EUR model 1 in 11,051 (0.09), EUR fundamental 0 in 4,286, USA news 0 in 3,952. Four passes are too few to rank regions or cells.

**3) Assumption checks** (README section 4)
- **#5 Two-point hit rate: Challenged.** Of 28 datasets with at least 80 stage-1 simulations this week, 12 are below 0.5%, 8 in 0.5–2%, 2 in 2–5%, 6 at or above 5% (median 0.7%). The middle band holds 10 of 28, against 7 of 39 last week.
- **#8 A hit indicates real signal: No change (Weak).** Luck share 1.9% (27.5 expected noise hits vs 1,456); only 1.7% of stage-1 hits reach the line (25 / 1,456), against 1.6% in the register.
- **E3 Hit-field priority: Supported, weaker.** Cells of fields that had already hit: 13.1% (1,249 / 9,534); other cells 2.6% (207 / 8,058). Positive in 10 of 14 datasets (18 of 18 in the register).
- **#10 Errors missing at random: Challenged.** All 50 errored simulations came from one EUR fundamental dataset and all 10 failed ones from one EUR model dataset. Last week 2,120 of 2,184 errors sat in two EUR datasets.
- **#11 Per-dataset limit and look size: No new evidence on the 1,600 limit.** 19 datasets stopped by the test after 80 to 320 simulations; none reached 1,600.
- **#13 Stopped datasets hold nothing: No new evidence.** 19 new stops; none was continued, so false negatives cannot be measured.
- **#20 Line thresholds predict passing: Weak.** 194 signals checked, 4 passed (2.1%).
- **#21 One family representative suffices: Challenged (n = 1).** A stage-1 EUR fundamental line record was never sent to the platform checks; it was submitted by hand on 11-05 and accepted.
- **#23 Correlation is the binding constraint: Challenged.** 24 of 190 failing signals (13%) include a correlation failure, against 75% in the register. Most common failures: in-sample Sharpe ladder 128 (67%), sub-universe Sharpe 57, concentrated weight 42, 2-year Sharpe 32, short duration 23. The population changed: from 11-03 more members per family are checked after a non-correlation failure, and the number of signals checked rose from 9 to 194.

**4) Logic changes**
- **11-03 · Family checks, verdict storage, queue order.** After a non-correlation failure, the scanner now checks up to 2 more family members with a different operator set; correlation or already-submitted still ends the family. Basis: on 11-03, 77 of 93 families failed on non-correlation reasons and 16 on correlation. A verdict is stored as soon as one check definitely fails, rather than re-asked every run. Paused datasets without an accepted signal now queue behind untried datasets in the same cell, and cells with equal priority alternate. Expected: more passes per family, fewer repeated checks, wider coverage.
- **11-04 · Submittable-check fixes.** Global sub-region Sharpe checks no longer block a Power Pool candidate, because two signals were accepted with them at warning. The history rule is 500 trading days (platform rule), not 4 years, because a signal with two years of history was accepted. Only correlation and already-submitted failures are stored permanently; other failures and Power Pool warnings are re-checked each run, because two signals stored as failing showed only a warning on the platform. Expected: fewer submittable signals marked not submittable.
- **11-04 · Power Pool AMER rule restored.** A global candidate with AMER sub-region Sharpe of 1 or less is blocked again, because this month's theme requires AMER Sharpe above 1.

**5) Risks / known issues**
- Missed submittable signals: on 11-05 a signal submitted by hand was accepted while the scanner reported none submittable (see #21). The number missed is unknown.
- Output file: the end-of-run message names the tonight-submittable file, but results are written to the general submittable file; the tonight file currently has 0 rows.
- Power Pool shortlist count: a reported small number of global candidates conflicts with more than 100 rows seen in the output file; not reconciled.
- Theme rules: the current theme was misread (one rule changed and reversed on 11-04). Correlation failures and queue order were also raised on 11-02; this week correlation is no longer the main failure (#23).
- One pass (EUR model, 11-02) has no already-submitted record by 11-06.
- One USA fundamental visit stopped on quota with an interactive login required.
- Unit tests were not re-run for this report.

**6) Next week**
Measure how many line records never reached checks (#21) and fix the output file name; break down the in-sample Sharpe ladder failures, now 67% of failing signals.

## 2026-10-31 · design v7, first live week

**Ran**
- v7 has run on the platform since 2026-10-28. Completed cells per day (stage 1 / 2 / 3): 10-28 1,545 / 286 / 0; 10-29 3,546 / 0 / 0; 10-30 3,305 / 0 / 0; 10-31 1,360 / 0 / 0 (partial).
- Totals through 2026-10-31: 58,567 records (95.4% completed, 3.8% errored, 0.8% failed); 41,622 stage-1, 8,907 stage-2, 5,190 stage-3 completed cells.
- Platform checks 2026-10-16 to 2026-10-30: 57 run, 9 passed, 48 failed; 36 of the 48 include a correlation failure.

**Found**
- Hit rate by dataset (39 datasets with at least 80 first-order simulations) ranges from 0% to 22.6%; pooled 9.8%, equal-allocation mean 4.2%.
- Early stopping: 21 stopped datasets used about 18% of the budget a full first-order visit would have used and yielded 13 hits in 5,886 simulations (0.22%).
- Cells of a field that had already hit hit again 19.4% of the time versus 2.2% for other fields (positive in 18 of 18 datasets).
- Template hit rates differ (chi-square 178 on 55 df): scale, rank, zscore and quantile 4.2-5.6%; std_dev, delay, delta and mean 0.6-1.1%.
- Replaying the current dataset gate over the logs: 27 of 40 datasets stop, 13 keep. Against H1 = 2% it saves 16,544 more simulations (27% of the logged 60,533) and loses 1,668 line records and 3 of the 9 passes. Seven datasets that ran 640 or more first-order simulations would have been stopped at 80 to 240; they produced 1,668 line records and 3 passes, all from one dataset whose value sat in a few fields. The gate treats a dataset as one hit rate and can miss such datasets (README, E10).
- No stage-2 or stage-3 lines on 10-29 to 10-31: those days were first-order only (below).

**Changed**
- README: restored the formulas (search space, hit, noise baseline, sequential test boundaries and increments, luck share) and added a worked example of three datasets, start to finish.
- README restructured as a problem statement, definitions, design with parameter origins, a 28-item assumptions table (assumption, dependency, consequence if wrong, test, evidence, status), evidence table, results and limitations, with figures and a table of contents.
- Regions of a theme-specific shortlist program were scanned first-order only from 10-29; the program was switched off on 10-31.
- Corrections to the 2026-10-27 entry: its first-order coverage (36 datasets) and record counts are superseded by the totals above.

**Open**
- 6 of the 70 private unit tests fail because they assume the theme program is on; the running scanner is unaffected.
- Dataset-gate false negatives: unmeasured beyond the 7 cases above; assumption 13 is now marked Challenged.
- Whether a cell came from a random or an adaptive round is not logged, so assumption 4 cannot be re-measured.
- No control arm: the allocation has not been compared with uniform allocation.
- 40 of 419 queued datasets have first-order records.

## 2026-10-27 · design v7 baseline

**What changed**
- The private scanner was rewritten as a layered package (statistics, sampling, queueing, storage, platform access, runner, pipeline), with policy separated from execution. 67 tests; results identical to the previous version on all 9 real datasets compared. A rollback tag marks the previous version.
- This public reference was aligned with v7: H1 hit rate 2% → 5%; a dataset with zero hits in its first 80 simulations is now abandoned immediately (previously after 240); the operating-characteristic table was recomputed exactly; README consolidated into one document with the full 28-item assumptions register. 13 tests.

**What the data show** (recomputed from run logs)
- 419 datasets queued, 36 with first-order logs (about 9%). 48,423 simulation records: 94.6% completed, 4.5% errored, 0.9% failed. About 11% of first-order records come from random sampling; the rest are adaptive and are not used to estimate rates.
- First random round, 35 datasets: 22 with zero hits, 5 with four or more. Two-point fit: about 25% of datasets at about 6%, the rest at or below about 0.5%.
- Within 15 datasets, cells of fields that had already hit hit at 17.9% versus 1.9% for other fields (stratified risk difference +13.3 points, positive in 15 of 15).
- Same-field adjacent-window Sharpe correlation 0.85-0.92. Correction to earlier public text: the earlier figures (0.70-0.87, an 18.1% vs 1.3-3.1% hit-rate contrast, 0.28-0.33 Sharpe dispersion, 0.2 first-result correlation) came from an older, smaller sample and were replaced by the values above (0.32 first-result correlation; Sharpe dispersion 0.25-0.38).
- The measured noise rate (0.15654%) equals the 10-year normal approximation; it would be about 2.5% for a 5-year history.

**Not verified**
- No live platform run of v7 yet.
- Within-dataset dependence: only 3 datasets have at least 3 random rounds.
- The 1,600 cap has no derivation.
- Noise rate per region and history length.

**Next**
1. Run v7 live for a week and log the first complete day.
2. Re-estimate the hit-rate distribution as more first rounds arrive.
3. Check the noise rate per region.
4. Audit abandoned datasets: re-test a random 1 in 10 with one extra round.
5. Template yield table from random-phase data only.
