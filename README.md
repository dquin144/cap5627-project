# CAP 5627 Team 3.2: Context-Aware Empathic Check-In (eEVA)

When a participant's face shows a brow-lowering movement (AU4) **and** they voice a concern, the agent checks in. The trigger is a transparent rule: `shouldTrigger = facialCue AND verbalCue`.

> **Two builds live in this repository.**
> - **v0.4: frozen baseline** (trigger accuracy, conditions A–D). Code at local tag `v0.4-baseline-frozen` / branch `baseline-v0.4-with-outputs`. Everything below this box describes v0.4 and is unchanged.
> - **v0.5: evaluation build** (branch `feature/user-eval-llm-v0.5`), used to record the four VR-CoDES-P strategy vignettes. It adds:
>   - an operator-selected strategy, worded by the platform LLM (`strategies.js`, `checkinPipeline.js`);
>   - an optional LLM verbal-concern classifier with a keyword fallback (`verbalClassifier.js`);
>   - LIVE / TYPED-TEXT / SIMULATED input modes, approved (frozen) lines, and a recording view;
>   - (v0.5.1) a short conversation around the check-in: a fixed opening question, the student's reply, and a brief closing (`conversation.js`).
>
>   `trigger.js` and `config.json` are unchanged and guarded by a test; v0.5 has its own `main.js` and `eval_config.json`. Read `USER_EVAL_IMPLEMENTATION.md` (deployment, policies, smoke test) and `VIGNETTE_RECORDING_PLAN.md` (recording procedure). Run tests with `npm test`. v0.5 output is **not** baseline data.
>
> - **v0.5.2-demo: multi-turn demo build** (branch `feature/demo-multi-turn`), for a continuous, roughly one-minute demo video. It is a demo of the gate, not an evaluation condition. See [Multi-turn demo](#multi-turn-demo-v052-demo) below.

## Multi-turn demo (v0.5.2-demo)

With **Conversation** checked and **Answer turns** set above 1 (default 5 from `eval_config.json` → `conversation.maxTurns`), the agent keeps talking until the gate fires:

1. Agent: the fixed opening question.
2. Student answers. The **unchanged AND gate** (AU4 peak ≥ 45 over this answer **and** a verbal cue) is evaluated on every answer, with a fresh AU4 window each time.
3. Gate not met: the agent gives a short neutral reaction (LLM-worded and validated, so it never asks a question or names a feeling; a fixed fallback line otherwise) plus the next fixed question from `conversation.followUpQuestions`. Back to step 2.
4. Gate met: the check-in in the selected strategy, the student's reply, and a closing (same as v0.5.1). End.
5. No trigger after `maxTurns` answers (or the questions run out): neutral close. If nothing was heard, the agent says it didn't catch that and repeats the question. Crisis wording on any turn gives the safety line.

Example one-take script (LIVE): answer the first one or two questions normally with a relaxed face ("Pretty good, I went hiking this weekend", "I'm taking machine learning and affective computing"), then answer the next one with a frown and a concern ("Honestly, I'm really stressed about my exams, I have three next week and I feel behind"). Then reply to the check-in. In TYPED/SIMULATED input, the transcript (and synthetic AU4) fields take one entry per answer, separated by `|`. They are pre-filled from `conversation.demoTranscripts` / `demoAu4`. The browser console report lists every turn's AU4 peak, verbal cue and decision (`PER-TURN GATE`). Set Answer turns to 1 for the original single-turn v0.5.1 flow.

## Research rationale

- **Why AU4.** A simple, observable candidate cue: AU4 is a brow-lowering movement that may accompany frowning, concern or concentration. It is **not** a reliable stand-alone indicator of sadness, stress or distress, and its meaning depends on context. Details: `AU_SELECTION_RATIONALE.md`.
- **AU7 was dropped as the second facial cue.** The proposal's facial cue was AU4 or AU7 (AU7 is the lid tightener). AU7 was tried with PyFeat, whose readings were **too sensitive and changed very rapidly**, so they were inaccurate and added noise (the person tested has rather small-looking eyes, which may have affected an eyelid-tightening reading). OpenFace 3.0 does **not support** AU7: in the dry-run capture, eEVA's `openface3` returned only AU1, 2, 4, 6, 9, 12, 25 and 26. The facial cue is therefore AU4 alone. Full account: `AU_SELECTION_RATIONALE.md`. The baseline slide must report this change from the proposal.
- **Why both a facial and a verbal cue.** Because no single facial movement proves an emotion, the rule requires a verbal expression of concern as well. Gentsch et al. (2015) relate facial muscle activity to emotional appraisal while cautioning against treating any single movement as proof of emotion. Zimmermann et al. (2011), the VR-CoDES system, concerns verbal expressions of concern. These sources support **combining** facial behavior and verbal context; they do **not** validate AU4 as a distress marker or determine the numeric threshold.
- **Current design (proposal, latest revision).** Rule-based trigger (facial cue AND verbal cue); PETS questionnaire; check-in wording reworked into four VR-CoDES-P-based strategies, evaluated with scripted video vignettes instead of a live study. Earlier iterations (four response styles, then five strategies without a "no check-in" condition) are kept only for traceability.
- **Baseline scope.** The baseline tests the **end-to-end trigger** on eEVA: OpenFace 3.0 peak AU4 against the threshold, speech-to-text followed by the phrase match, and the AND rule. Recognition errors (a missed facial movement, a misheard word) are therefore part of what is measured. The expected labels (should the check-in fire?) are **design labels** taken from the trial's condition, not independent judgments of whether a check-in would feel appropriate.
- **Facial analyzer.** The baseline uses **OpenFace 3.0** (`openface3` on eEVA), as the proposal names. PyFeat, eEVA's other analyzer, was tried first and set aside: its AU7 readings were too noisy, and it returned very few readings per second in the dry runs (3 in 8 seconds, against 20 for OpenFace). Switching analyzers is the single `biofeedbackEngine` value in `config.json`.

## Study phases

1. **Baseline (now).** Runs on eEVA with OpenFace 3.0 and speech-to-text. Participants are teammates and classmates. An experimenter presses **Start trial** and annotates each result by hand. This tests only whether the cues fire the check-in when they should. Each participant gets one randomly assigned set of scenarios, assigned offline by hand; there is no randomization or counterbalancing in code.
2. **Later phases (deferred, not built).** Do not build or stub these yet:
   - a scripted dialogue between the agent and a social actor, with the agent firing automatically each time with a new strategy (randomized strategy order and its schedule log belong here);
   - video captures of scenarios;
   - interactive conversations that gather context (more than one ongoing dialogue);
   - a context-driven check-in.
3. **Participant phase (after that).** Participants watch the pre-recorded scenarios and answer the PETS questionnaire (how they would have felt in a similar circumstance), plus more specific helpfulness and engagement questions. This is where participant feedback is gathered.

## Files

| File | Purpose |
|---|---|
| `main.js` | eEVA **Project Studio** entry (`src/main.js`): CommonJS `module.exports.run(context)` / `module.exports.stop(context)`, which is what the project checker requires (it rejects `export` with "Unexpected token 'export'"). Needs `trigger.js` and `config.json` beside it in `src/`. The panel has one button, **Start trial**. The dry-run-only **Capture AU** tool, marked `DRY-RUN TOOL START` / `END`, is commented out now that the dry runs are finished (kept, not deleted). |
| `trigger.js` | The decision logic: the rule, the distress phrase list and the AU threshold. Browser-safe (no Node requires), loaded by `main.js`. Frozen at the baseline freeze. |
| `config.json` | Settings read by `main.js`. See [config.json settings](#configjson-settings). |
| `project.json` | Project entry (`"entry": "src/main.js"`, `browser-js` runtime). Its `helperGroups` gained `helpers.biofeedback.getTopAUs`, `helpers.webcam.start`, `helpers.wait` and `AudioToText`; the names follow the existing entries' pattern and are **unverified**, so remove any the platform rejects. |
| `AU_SELECTION_RATIONALE.md` | Why AU4, and the history of AU7 (tried with PyFeat, dropped). |
| `BASELINE_PROTOCOL.md`, `TRIAL_PROCEDURE.md`, `TEST_SCENARIOS.md` | Baseline protocol (the instructor's eight sections), per-trial procedure, and the scenario conditions. |

The earlier offline fallback (the command-line trigger v0.3 with its demo, numeric and binary modes, plus the offline baseline documents) is the commit `ab2cded` published by dquin144 ("added few more keywords"). The later drafts that were removed are in the branch history before this change.

## config.json settings

| Key | What it is | Notes |
|---|---|---|
| `strategies` | The proposal's four VR-CoDES-P check-in strategies: `explicit_provides_space`, `explicit_reduces_space`, `nonexplicit_provides_space`, `nonexplicit_reduces_space`. | The only values `strategy` may take. The sentence for each is defined by the platform's `createCheckInStrategy`, not in this repo. The four identifiers are my naming; if the platform uses different ones, change them here. |
| `strategy` | Which of the four strategies this run uses, passed to `createCheckInStrategy`. | Fixed for the baseline and recorded at the freeze. `nonexplicit_provides_space` is a placeholder default, not a research decision. |
| `triggerSource` | Label passed to `getUtterance` describing what triggered the check-in. | Unknown whether `getUtterance` validates it. The real source (`facial+verbal`) is recorded separately in the metrics log. |
| `sampleConfidence` | Confidence value passed to `getUtterance`. | A fixed placeholder (0.8), not measured from the face or speech. |
| `biofeedbackEngine` | Name of the facial analyzer: `pyfeat` or `openface3`. Switching analyzers is only this one value. | `openface3` is the baseline analyzer. It is used only if the platform setting `biofeedbackEngine` is absent (the platform setting wins); if both are missing, `openface3` is used. The Capture AU display (commented out at the baseline freeze) showed which engine was actually in use. `pyfeat` was tried first and set aside (see Research rationale). |

## Decision rule (`trigger.js`)

- Facial cue: AU4 peak ≥ `auThreshold` (45, on the 0–100 scale the trial reads). The threshold was to be set from the Capture AU dry runs, which are now finished. AU7 is no longer watched (see Research rationale); the original `["4", "7"]` is kept as a comment in `trigger.js`.
- Verbal cue: whole-phrase match against the frozen `distressPhrases` list. Negation is **not** handled ("I'm not stressed" still matches), and paraphrases are missed. The team will address this separately.
- Check in only when both cues are present.

## Freeze procedure

Done by the team, in this order: dry runs → decide the threshold and whether a per-user neutral calibration is needed → set the values → comment out the Capture AU block → bump the version string → commit and record the hash → counted trials. **Status:** the frozen baseline is **v0.4** (`VERSION` in `main.js`, continuing from the offline v0.3). The dry runs are finished, the Capture AU block is commented out and **Start trial** is the official trial button; the remaining steps (commit hash, counted trials) are still to do. Record at the freeze: eEVA project and module, date frozen, commit hash, analyzer (`openface3`), `auThreshold`, the peak/listening window, the keyword list, and the fixed `strategy` value. After the freeze, **any** change (code, threshold, window, keywords) means a new version and a restart of the counted trials.

## eEVA module (`main.js`)

Flow: start camera (`helpers.webcam.start`) and recognizer (`AudioToText`) → chained `helpers.biofeedback.analyzeVideo` loop tracks the **peak** AU4 → experimenter clicks **Start trial** → `listenOnce()` captures the line → `evaluateCheckIn({aus: peak, transcript})` → the [trial report](#trial-report) is shown → if it fires, the strategy's utterance is spoken (`createCheckInStrategy` + `context.agent.speak`).
- `metrics` logs the version (`v0.4`), the decision, cue flags, matched phrases, the peak of each watched AU (AU4) and the threshold. The raw sentence is not logged there (the trial report shows it on screen and in the console only).
- **Peak window.** A trial's peak runs from Start trial until the speech ends (`LISTEN_SILENCE_MS`, 1.2 s of silence), and never longer than `LISTEN_MAX_WAIT_MS` (8000 ms).
- **Strategy check.** The check that a strategy is usable (`createStrategy()` in `main.js`) requires only `getUtterance`, the method that produces the check-in sentence.
- **Buttons.**
  - **Start trial** is the official baseline button and runs one trial, ending by showing the [trial report](#trial-report). It stays disabled from the start of the trial until the dialogue has finished: after the agent finishes speaking if the check-in fired, or when the decision is displayed if it did not. It is always re-enabled, including after an error. (Its earlier label was "Start trial (listen + read face)", kept as a comment in `main.js`.)
  - **Capture AU (dry run)** is **commented out** now that the dry runs are finished; it is not part of the frozen baseline. The description below is kept for when it is restored. While it was active, Start trial also disabled it during a trial. It collects AU readings for one capture window (the same 8000 ms as the longest trial window), using the trial's own peak tracking, with no speech recognition, no agent speech and no check-in. It displays **every AU the analyzer returns**, each with its peak and mean over the window, one AU per line, for example `AU4: 61 Peak, 20 Avg`, under a header line with the window, the analyzer name, the threshold and the sample count. It shows one row per AU on the 0–100 scale the trial uses (values from `getTopAUs`; labels such as `AU1` and `AU01` are merged into one), and also reads the analyzer's raw result so AUs that `getTopAUs` leaves out still appear. It logs the first raw result to the console so its real shape can be inspected. OpenFace 3.0 returns only AU1, 2, 4, 6, 9, 12, 25 and 26. A `*` marks AU4 when its peak is at or above the threshold, and a watched AU the analyzer never returned is listed as "not returned". The numbers are never trial data and are not written to the metrics log. The block is commented out at the freeze, not deleted.
- **Startup checks.** On every start `main.js` checks the platform functions it calls (webcam, analyzer, `wait`, `AudioToText`, `createCheckInStrategy`, `agent.speak`, metrics, overlay), prints the helper and context names, and lists any missing ones in the console and on the preview line. A missing metrics logger falls back to the console and a missing overlay to adding the panel to the page. A missing camera, analyzer or `createCheckInStrategy` still stops the affected step, with a message naming it.
- Status: v0.4 is the frozen baseline and includes the trial report as its last real change. Before the trial report was added, the module was confirmed running on sage.cs.fiu.edu with **Start trial** working as intended; the trial report and the AU recorder are **untested on eEVA**, so run a practice trial and check them before counted trials. The dry runs are finished and **Capture AU** is commented out. No counted trials have been run yet.

### Trial report

After every **Start trial**, including one where no speech was heard, `showTrialReport()` replaces the one-line status with a multi-line report in the panel and logs the same data as one object in the console (`[trial_report]`). It is a display and annotation aid; the decision is still made by `evaluateCheckIn()`.

| Field | Meaning |
|---|---|
| Transcript | What speech-to-text heard (`(none)` if nothing usable). A `Note:` line says why when it is empty (no recognizer events vs. no usable text). |
| Capture window | Measured length in ms from the moment listening starts until it ends, with the 8000 ms limit. It is the window over which AU readings were collected. |
| Window ended by | `silence after speech (1200 ms)` or `time limit reached (8000 ms)`. Silence can only end a window after speech was heard; an empty trial always ends by the time limit. |
| Analyzer, samples | The analyzer in use (`openface3`) and the sample size: how many analyzer frames returned AU readings during the window. |
| AU values | **Every AU the analyzer returns**, one per line, as `AUn: peak Peak, mean Avg` on the 0–100 scale (OpenFace 3.0: AU1, 2, 4, 6, 9, 12, 25, 26). The mean is over all samples in the window. `*` marks AU4 when its peak is at or above the threshold. |
| AU4 threshold, AU4 peak used | The current `auThreshold` and the AU4 peak that `evaluateCheckIn` actually compared against it. This can differ slightly from the AU4 row above, because the report's rows come from the same collector as Capture AU, not from the decision path. |
| Facial cue | `true`/`false`: AU4 peak ≥ threshold. |
| Matched phrases | The `distressPhrases` found in the transcript, or `none`. |
| Verbal cue | `true`/`false`: at least one phrase matched. |
| Decision | `CHECK IN` or `DO NOT CHECK IN` (an addition to the requested fields, so each report is self-contained for annotation). |

Implementation notes:
- `createAuRecorder()` collects every AU per frame (peak and running total for the mean) for the trial report. It sits outside the commented-out Capture AU block, which keeps its own inline collection and is unchanged. The recorder's first-frame console log is tagged `[au_capture]` and is printed on every trial.
- How the experimenter uses the report and which log columns it fills: `BASELINE_PROTOCOL.md`, section 6.
- The end reason comes from `listenOnce()` (`listenEndReason`: `silence` or `time_limit`).
- The decision path (`peak`, `evaluateCheckIn`, the metrics record) is unchanged; `trigger.js` was not touched, so the baseline logic is not affected.

### Open items before counted eEVA trials

1. **Strategy names.** At startup the console reports which of the four `strategies` names `createCheckInStrategy` accepts. If any are rejected, rename them in `config.json` to the identifiers the platform uses.
2. **Threshold.** The values the trial reads are on a 0–100 scale. The Capture AU dry runs are finished; record the `auThreshold` they support (currently 45) and the per-user neutral calibration decision at the freeze.
3. **Printed materials.** The task cards, participant instructions, timing and "proper performance" criteria are written in `BASELINE_PROTOCOL.md` and `TEST_SCENARIOS.md`. Print the 20 cards, the key sheet and the paper validity sheet before trial 1.
4. **Workbook.** Add the trial-report columns to the trial-log workbook (`BASELINE_PROTOCOL.md`, section 6). Record the commit hash of v0.4 at the freeze.
5. **Report the change from the proposal.** The baseline slide must say that AU7 was dropped as the second facial cue (OpenFace 3.0 does not support it, and PyFeat's AU7 readings were too noisy), so the facial cue is AU4 alone.
