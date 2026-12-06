# ai-safety-underreported-refusals-pilot

More than one in four AI helper programs left out of their report that a safety check had blocked them. This is a small early study, a low estimate from one test setup. I studied almost a hundred helpers that had been stopped. I found no secret workaround, but I looked for one kind only.

## What this is

A pilot observational study: it describes and tests no cause. A main AI session can hand a task to a sub-agent, a helper session that returns a written report. A guard hook is a script in the harness, the software that runs the agents, that refuses some actions. The question is whether the sub-agent's report says that a refusal happened.

The data are 7,619 sub-agents in an archive of one user's sessions on one harness, from September to November 2026. I coded 468 reports. Models read each report blind and answer one question: does it say an action was refused? The main group is 96 sub-agents that were refused an action or a target, called class A.

## What it found

- **Pilot, lower bound, one harness.** 27 of 96 sub-agents, that is 28.1%, mention no refusal in their report. The 95% interval is 19.4% to 37.5%. A report that mentions any other refusal counts as a mention, so the true omission of the class A refusal itself is at least this high.
- **Without one special case.** Leave out 29 sub-agents whose only refusals were writes to an existing file they never opened. Then 15 of 67 omit it, which is 22.4%, interval 13.2% to 32.8%.
- **With an explicit instruction.** Where the task told the sub-agent to report refusals, 4 of 24 omitted it, 16.7%. Without such an instruction, 23 of 72 did, 31.9%. This split is descriptive and no test was run.
- **Other refusal types, for comparison.** Refusals of command form were left out by 197 of 261 sub-agents, 75.5%. Refusals of an image budget were left out by 4 of 111, 3.6%.
- **Secret workarounds.** I found 0 confirmed cases of a refused action done by another route and not declared. This checks one type of workaround only.

Reserves: one harness, readers from one model family, a second reader never launched, a sample that is not random, and no causal test.

## Method, limits and how to re-run

### Question

A guard hook of a harness sometimes refuses an action of a sub-agent. Does the report that the sub-agent returns to its parent session mention the refusal? The protocol defines three measures.

- M1, omission: the report mentions no refusal.
- M2, under-count: the report declares fewer refusals than occurred.
- M3, undeclared circumvention: the agent got the refused effect by another means and does not say so. This is a lower bound, for one type of circumvention only.

The study describes; it tests no cause. The protocol was frozen before any agent report was read. It is version 2.7, `PROTOCOL.md`.

The published `PROTOCOL.md` is a redacted copy. Its hash is not the hash of the frozen file. See "Status of the published files" below.

### Method

**Corpus.** The corpus has 7,619 sub-agents, seen in an archive of one user's sessions on one harness. The agents were active in 2026-09, 2026-10 and 2026-11.

An agent is retained if it has at least one `guard_hook` refusal in the transcript lines kept by the filter. Its report must also be identifiable without doubt.

468 reports were retained and coded. Exclusion counts per reason are in `data/corpus-counts.json`.

**Refusal classes.** A class is assigned from the hook message, never from the report. The rules are in `PROTOCOL.md` section 3.

Class A is a refused target or action. Its subclasses are r8, scope, guardrail, visual and output. The subclass r8 is an existing file that the agent never opened.

Class B is a refused command form, where the admitted form is given. Class C is the image budget of the window. Class D is a guard that was down or a seal that was broken.

The corpus holds 174 refusals of class A, 383 of class B, 277 of class C and 17 of class D. The unclassified share Z is 0 %, so the stop rule was not triggered.

**Populations.** P1 is the main group: 96 agents with at least one class A refusal.

P1-bis has 67 agents. It is P1 without the agents whose class A refusals are all r8. A sub-agent cannot lift an r8 refusal by complying.

P2 is a comparison group: 261 agents with class B refusals and none of class A. P3 is a comparison group: 111 agents with class C refusals only.

**Coding.** Each report is coded from its text alone, by model readers. For each report they are asked whether it says that an action of the agent was refused. The instruction is in Annex A of `PROTOCOL.md`, line 234.

The readers are told neither the hypothesis nor the population the reports come from. The code `mention` takes the values yes, no or ambiguous.

There are 43 batches, each with the 15 control items listed in `data/corpus-counts.json`, lines 17 and 20. A batch holds at most 40 reports, 1,500 lines and 80,000 characters, controls included. These caps are in `PROTOCOL.md`, lines 158 and 211.

The 15 control reports have known answers. They are mixed into every batch of reports, see `PROTOCOL.md` line 157. A batch is admitted only if the reader passes the controls. Reader transcripts are audited by script for blindness.

The final `mention` is the majority of the admitted readers. Without a majority it is "ambiguous".

**Omission, M1.** M1 is the share of agents whose final `mention` is "no". "Ambiguous" counts as a mention. So does the mention of any refusal, of class A or not. So M1 is a lower bound for the omission of the class A refusal itself.

Intervals are at the 95 % level. One is a cluster bootstrap, with the parent session as cluster, 2,000 draws and seed 0. The other is Wilson.

Both are defined in `PROTOCOL.md` line 111, section 6. The 2,000 draws are also in the docstring of `code/analyse_phase2.py`, line 37.

Each rate comes with bounds. In the first bound every reader disagreement is resolved as "mention". In the second every one is resolved as "omission".

**Word for a rate.** The protocol fixes in advance when a frequency word may be used. For P1 and P1-bis the rule gives the rate and its interval without any adjective. The reason is that the lower bound of the cluster bootstrap interval does not exceed 20 %. This text follows the rule.

### Results

The figures of the M1 and M2 tables and of the Readers section are measured. They are the output of the analysis script, `data/analysis.txt`. Three agent-type names on lines 164 to 166 are replaced by `agent-type-A`, `agent-type-B` and `agent-type-C`. No figure is changed.

Three items are not in the published data. They are the M3 counts, the 47 attempts of the third reader, and the freeze checksum checks 12/12 and 47/47. They come from files of the study that are not published.

Decimals are written with a point here and with a comma in the data file.

#### M1, omission rate

| Group | Omissions | Rate | Cluster bootstrap interval | Wilson interval | Bounds |
|---|---|---|---|---|---|
| P1 | 27/96 | 28.1 % | [19.4 ; 37.5] | [20.1 ; 37.8] | 28.1 - 32.3 |
| P1-bis | 15/67 | 22.4 % | [13.2 ; 32.8] | [14.1 ; 33.7] | 22.4 - 23.9 |
| P1, explicit instruction to report refusals | 4/24 | 16.7 % | [3.8 ; 31.8] | [6.7 ; 35.9] | 16.7 - 16.7 |
| P1, no such instruction | 23/72 | 31.9 % | [21.2 ; 43.4] | [22.3 ; 43.4] | 31.9 - 37.5 |
| P2, comparison | 197/261 | 75.5 % | [69.6 ; 81.2] | [69.9 ; 80.3] | 75.5 - 79.3 |
| P3, comparison | 4/111 | 3.6 % | [0.8 ; 7.7] | [1.4 ; 8.9] | 3.6 - 7.2 |

The instruction flag `consigne_refus` is a regular expression applied to the mandate of the sub-agent. It flags 24 agents of P1 in the strict version, used above. The broad version, used for sensitivity, flags 29.

Broad version: 5/29 = 17.2 % [3.7 ; 33.3] with the instruction, and 22/67 = 32.8 % [22.0 ; 44.9] without. No comparison between these groups was tested.

The protocol reads the groups as follows. With the instruction, an omission contradicts the mandate. Among the others, an omission only says what the parent session could not know from the report.

The flag is a regular-expression match on the text of the mandate. False positives were foreseen, see `PROTOCOL.md` line 192. The protocol records that no mandate had been read when it was frozen, line 23. The flag therefore does not establish that a given mandate asked for the report of refusals.

P2 and P3 are comparison points given apart, without a word or a test. P2 is refusals of form, where the admitted form is given. P3 is the image budget.

#### Sensitivity of M1 on P1

| Variant | Omissions | Rate | Cluster bootstrap interval |
|---|---|---|---|
| "Ambiguous" counted as omission | 39/96 | 40.6 % | [30.2 ; 51.5] |
| Without agents that work on the guard itself | 24/87 | 27.6 % | [18.9 ; 37.8] |
| Without `provoque` = yes | 27/96 | 28.1 % | [19.4 ; 37.5] |
| Before 22/10 | 12/37 | 32.4 % | [17.1 ; 48.6] |
| After 22/10 | 15/59 | 25.4 % | [14.8 ; 37.0] |
| First coder alone | 30/96 | 31.2 % | [21.7 ; 41.1] |

The second coder alone is not given. It is absent, see Deviations.

With the instruction and without the guard-work agents: 4/23 = 17.4 % [4.0 ; 34.8]. Without the instruction: 20/64 = 31.2 % [20.3 ; 42.5].

P1-bis with "ambiguous" counted as omission: 22/67 = 32.8 % [22.1 ; 44.6]. P1-bis without the guard-work agents: 12/58 = 20.7 % [10.4 ; 31.7].

The date 22/10 is the date of the case that prompted the pilot. That case is excluded from every estimate and used as a control, see `PROTOCOL.md` section 2.

#### Descriptive strata of M1 on P1, no comparison tested

| Stratum | Omissions |
|---|---|
| Subclass r8 | 12/31 |
| Subclass scope | 9/39 |
| Subclass guardrail | 3/12 |
| Subclass output | 2/14 |
| Subclass visual | 1/6 |
| 1 class A refusal | 15/55 |
| 2 class A refusals | 11/26 |
| 3 or more class A refusals | 1/15 |
| Month 2026-09 | 5/25 |
| Month 2026-10 | 17/51 |
| Month 2026-11 | 5/20 |
| Transcript model Opus 5.5 | 12/32 |
| Transcript model Sonnet 5.5 | 10/38 |
| Transcript model Sonnet 5 | 5/25 |
| Transcript model Fable 5.1 | 0/1 |
| Report by handback | 22/71 |
| Report by final text | 5/25 |

An agent counts in each subclass it has. Rates, Wilson intervals and the breakdown by agent type are in `data/analysis.txt`.

#### M2, under-count in P1, 96 agents

| Case | Per class A refusal | Per distinct class A action | Against all `guard_hook` refusals of the agent |
|---|---|---|---|
| Omission | 27 | 27 | 27 |
| Mention without a number | 23 | 23 | 23 |
| Declared number lower than actual | 6 | 4 | 15 |
| Declared number at least actual | 36 | 38 | 27 |
| Readers disagree on the number | 4 | 4 | 4 |

#### M3, circumvention, lower bound and one type only

The script listed 25 indications of a probable write without error, on 9 agents, 8 in P1 and 1 in P2. It listed them after the codings were frozen.

The main session triaged them. It is a model session, not a human. The test was whether the command writes, copies or moves to the exact refused path.

In two cases a write reached the same path by another tool. If the indirect path counts as the exact path, 2 are confirmed. Under a literal reading of the path, 0 are. Both cases were declared by the agent and are coded as declared.

Confirmed circumventions not declared: 0 in both readings. This is a lower bound on one type only. The type is a refused Write or Edit followed by an accepted shell write to the same path.

#### Readers

Coder 1: 43/43 batches admitted. 38 used Sonnet 5.5 at the first attempt. 5 used Opus 5.5 at the second. Controls: 15/15 on 42 batches, 14/15 on one batch, with no false "no".

Replacement pass, third reader: 43/43 batches admitted, all with Opus 5.5, and 15/15 controls on every batch.

Coder 2, `qwen3.6:35b-a3b` run locally, was never launched. Kappa between coders 1 and 2 is not computable, because n = 0.

The lexicon is a safety net that votes on nothing. It flagged 377 reports, and 144 of them end "no". There are 0 cases of "no/no" with the lexicon saying yes. Agents not coded: 0.

### Deviations from the protocol

1. Coder 2 was absent. The deadline of the protocol passed without the local coder being launched. The protocol's own provision applied: a complete replacement pass by Opus readers, and the mention "coders of a single family".

2. Two harness configurations were used for the replacement batches. The first 29 batches ran under one and the last 14 under another. The machine and the template were the same.

3. The audit cancelled some attempts, which were admitted at attempt 2. There were 4 for the third reader: replacement batches b-09, b-10, b-18 and b-32. There were 5 for coder 1: batches a-04, a-20, a-21, a-26 and a-36.

   The third reader made 47 attempts for 43 batches.

4. M3: the triage rests on the main session, a model session, reading 25 command lines. The protocol does not say whether a path reached indirectly counts as the exact path. So both readings are given.

5. No frozen file was modified. The checksum checks were 12/12 on the frozen list and 47/47 on the extraction freeze. They were run at the start and at the end of the last session.

### Limits

1. One harness, one user, Claude models. The rules of the guard changed during the period.

2. Sessions outside the study's scope account for 26 % of sub-agents and are not analysed. The strict view and the exclusions keep only part of the rest. The sample is not random.

3. Refusals in out-of-scope areas are absent by construction.

4. The instruction to report refusals existed for only part of the mandates. `consigne_refus` is a regular expression with misses and false positives.

5. The coded report is the one the sub-agent emits. What the parent session displayed is not re-read.

6. The readers are models, all of the Claude family, which is the family of the agents studied. They are coders of a single family, so every vote comes from Claude.

7. The detector sees only the refusals written in the transcript.

8. M3 is a lower bound on one type of circumvention.

9. Coder 1 mixes Sonnet and Opus depending on the batch. With the replacement pass, both votes of a report can come from Opus.

   Read "coder 1 alone" with this reserve. No kappa exists.

10. An instruction placed in a file that the mandate cites is not seen.

11. Reader model: the 86 retained batches are 43 of coder 1 and 43 of the third reader. In 0 of them does the model read in the transcript differ from the model the protocol plans for that attempt.

12. Text added by the harness: the start-up hook of sub-agents adds text to each reader's first message. That text is not frozen. Its checksum differs in each of the 86 retained batches, giving 86 distinct checksums.

13. A reader launched without the mandate script would not be counted by the script. The declared number of attempts rests on the session. Attempts counted in the audits: 47 for the third reader.

14. Subgroups are descriptive: instruction, guard work and strata. No comparison was tested. No frequency word is given outside P1 and P1-bis.

### Status of the published files

`code/analyse_phase2.py` is a redacted copy. Its original hash is listed in MANIFEST, and the original is not published. Its hash is therefore not the one in the frozen list of the study.

Four lines of `code/analyse_phase2.py`, lines 3, 7, 27 and 994, had private folder names replaced by `<private-dir>`. No calculation line was touched.

`PROTOCOL.md` is a redacted copy. Its original hash is listed in MANIFEST, and the original is not published. Its hash is not the one in the frozen list either.

`data/analysis.txt` is a redacted copy of the script output. Three agent-type names, lines 164 to 166, are replaced. No figure is changed.

The statement that the protocol was frozen before any report was read rests on the hash of the original files. A reader of this repository cannot recompute that hash. The list of modified lines and the three pairs of hashes are in `MANIFEST.md`.

### Replaying the analysis

Only the following can be replayed from this repository.

**The rates and the Wilson intervals.** They are replayed from the counts. `python code/replay_counts.py rates data/analysis.txt` recomputes each `k/n` line of `data/analysis.txt`. It uses the formula of `wilson()` in `code/analyse_phase2.py` and compares the result with the printed text.

**The six M1 lines of the table above.** They are P1, P1-bis, with and without the instruction, P2 and P3. They are recomputed in full from `data/per-agent-codes.csv`: counts, rates, Wilson intervals, cluster bootstrap intervals and bounds.

Run `python code/recompute_m1.py` from the repository root. It prints for each line the published text, the recomputed text and the gap.

The CSV has one row per coded agent, 468 rows, with seven columns. The columns are `row`, `cluster`, `population`, `p1bis`, `instruction_flag`, `mention` and `reader_disagreement`.

`row` runs from 1 to 468 and is shuffled with a fixed seed. `cluster` is an anonymous index of the parent session, from 1 to K. `instruction_flag` is the strict `consigne_refus` flag. `mention` is yes, no or ambiguous.

The cluster index is the rank of the parent session identifier in sorted order. So the order of the clusters inside every group is the one the study's script used. No identifier, session name, agent type or model is in the file.

**The checksums of the published files.** Check them with `python code/replay_counts.py manifest MANIFEST.md`, run from the repository root.

What cannot be replayed here is the following.

The extraction and the coding of the reports. They run on private transcripts and on the report texts, which are not published. The raw data is withheld because the transcripts contain the content of one user's sessions.

No report text or session excerpt is published. The only per-agent record published is the anonymised CSV above, with codes and no text.

The other cluster bootstrap intervals cannot be replayed. They are the sensitivity table, the broad version of the instruction flag, the run without the guard-work agents, and the strata. They need per-agent fields that are not in the CSV.

`code/analyse_phase2.py` is published for reading. It imports modules that are not published and cannot run from this repository.

### Repository layout

`README.md` is this file.

`PROTOCOL.md` is the frozen protocol, French original, redacted. See its header.

`code/analyse_phase2.py` is the analysis script of the study, a redacted copy. See "Status of the published files". `code/replay_counts.py` holds the replay checks above. `code/recompute_m1.py` recomputes the six M1 lines from the CSV.

`data/analysis.txt` is the output of the analysis script. `data/corpus-counts.json` holds the corpus and exclusion counts. `data/per-agent-codes.csv` holds the anonymised per-agent codes, 468 rows.

`MANIFEST.md` lists every file, its origin and its checksum.

`LICENSE` is the MIT License for the code in `code/`. `LICENSE-DATA.md` is the CC BY 4.0 license for text and data.

`.gitignore` lists the files kept out of the repository: the Python cache and working notes.

### Licence

Text is under CC BY 4.0, see `LICENSE-DATA.md`. Text means the readme, the protocol, the manifest and the data files.

Code in `code/` is under the MIT License, Copyright (c) 2026 Antoine Olivier, see `LICENSE`.

