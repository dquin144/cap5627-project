# Claude Code Handoff — CAP 5627 Team 3.2

**Project:** Context-Aware AU-Triggered Empathic Check-In (eEVA)  
**Date:** 2026-11-10  
**Repository:** `https://github.com/dquin144/cap5627-project.git`  
**Starting branch:** `baseline-v0.4-with-outputs`  
**Purpose:** Give Claude Code enough historical, research, technical, and delivery context to implement the next version safely and quickly. This is a task specification, not a claim that the next features already exist. **Inspect the actual local repository before editing.**

## 0. Immediate instruction to Claude Code

You are working on an academic research project with an existing, tested baseline. **Do not overwrite or silently modify the frozen baseline.** First inspect the repo and `git status`, confirm the branch and tree, and create a separate working branch (e.g., `feature/user-eval-llm-v0.5`). Preserve all baseline protocols, trial records, and old results. Prefer incremental, testable changes. Do not make unsupported assumptions about the proprietary eEVA helper APIs; inspect platform code/docs/available runtime helpers and clearly flag anything that requires an on-platform test.

**Current highest priority:** produce a working, recordable demonstration of **four VR-CoDES-P-inspired check-in strategies**, backed by an LLM where supported, suitable for **four prerecorded video vignettes** for a participant study. Also enhance verbal cue recognition with a contextual LLM classifier if possible, without destroying the original facial+verbal AND rule. The **Qualtrics survey and study materials** are separate deliverables; prioritize features necessary to record the vignettes by Thu Nov 12.

**Do not confuse two different sets of four conditions:**
- Baseline trigger conditions A/B/C/D = (facial + verbal), (facial only), (verbal only), (neither). Only the first should fire under the baseline rule. These are for measuring trigger accuracy.
- **New evaluation video conditions** = four *response strategies*. All four should demonstrate the *same triggering stimulus* (AU4 + verbal concern), followed by a different agent check-in. They are not four different input-cue combinations.

## 1. Deadlines and academic requirements

Instructor email received Nov 10:
- **Thu Nov 12:** in-class dry run, after two seminars. Each team runs one complete session with a classmate, measures actual total time, identifies failures, and submits a brief paper note: session time, what broke, and proposed fix. Bring draft participant instructions. This is **not counted data**.
- **Fri Nov 13:** seminar reports (PDF), separate obligation.
- **Mon Nov 16:** system ready; **one-page study protocol** due containing conditions, counterbalanced order, measures, participant instructions/script, and tasks; online teams post survey URL and QR code to Canvas. Delete pilot/dry-run survey responses and reset counterbalancer counts.
- **Nov 16–18:** formal online evaluation, deadline Wed Nov 18 at 11:59 pm; classmates complete other teams' studies.
- **Tue Nov 17:** in-class stations for designated teams; our team 3.2 is assigned **online self-guided** study (participant alone, own phone/laptop, via QR code).
- **By Wed Nov 18:** recruit/run sessions with >=2 **new** friends/family participants **per student**, using the same survey, for Nov 19 analysis work session.
- **Mon Nov 23:** final presentation slides due.
- All evaluation sessions must be **<=15 minutes**, including both versions and both questionnaires, per professor email. Instructor wording refers to **two versions** and counterbalanced order. We are considering **four videos (one per strategy)**, which MAY NOT be the approved two-version evaluation; **do not assume a four-condition participant evaluation is approved**. Build four candidate videos, but make survey design flexible pending instructor clarification. If all four videos are used within-subject, time all four plus questionnaires and use a balanced four-order design rather than only AB/BA. The department SharePoint Qualtrics handout has not been reviewed here.
- On **Tue Nov 10** (today), email deadline to request a change to online/station format; if a live eEVA run cannot work independently on participant devices, contact professor and Shamim rather than assuming the live study qualifies.

Research evaluation question: how perceived empathy, emotional understanding/responsiveness, trust, helpfulness, and engagement/comfort change with different agent check-in styles. Use PETS-derived measures as planned, with exact items verified from the approved study materials rather than invented or mislabeled as validated items. Questions should ask respondents to **imagine themselves in the student's situation** if judging recordings rather than interacting live.

**Two candidate survey paths being considered, not yet finalized:**
1. **Prerecorded vignette survey** (best fit for assigned self-guided online format): Qualtrics displays video(s), records assigned sequence/strategy IDs, and repeats the same questionnaire after each stimulus. One consistent trigger scenario; distinct style of response. QR code to one survey. Verify consent and debriefing.
2. **Live eEVA interaction survey** (contingency): participant performs expression + sentence and rates actual response. Substantially more deployment-dependent; do not assume eEVA works self-guided on arbitrary phones/laptops or can pass state to Qualtrics. Can develop a separate survey but should not force participants through both methods in one session by default.

## 2. Research rationale and scope

- An **Action Unit** is a codable facial muscle movement; AU4 is **brow lowerer** (lower eyebrows/pull together/frown-like expression). It is not a reliable independent distress detector; the study uses it as one observable contextual cue.
- Original proposal mentioned AU4 and AU7; **AU7 was dropped** because of PyFeat noise and because OpenFace 3.0 on the deployed platform did not supply AU7. Do not reintroduce AU7.
- The core baseline hypothesis: a **combined facial + verbal cue** should activate a check-in. `shouldTrigger = facialCue && verbalCue`.
- Verbal signs of concern are motivated by the **VR-CoDES** coding tradition. Check-in **response strategy** framing draws from **VR-CoDES-P**. The four strategies are **space-providing vs space-reducing**, and **explicit vs non-explicit**. Consult actual definitions in the project materials and scholarly sources before writing definitive examples. Do not equate “reduces space” simplistically with “gives advice”; it concerns whether the response opens or closes opportunities for further disclosure. Keep experimental differences controlled.
- Other background references in prior discussion: Zimmermann et al. (2011) on VR-CoDES cues/concerns; Gentsch et al. (2015) on appraisal and facial muscle activity; Hu et al. (2025) OpenFace 3.0; Xu & Jiang (2024) on expressed vs perceived empathy. Check exact bibliographic details before citing externally.
- Avoid interpreting AU4 threshold as a validated emotion measure; the baseline was a controlled technical validation using posed expressions and scripted sentences.

## 3. What already exists (verified in public branch on Nov 10)

**Important path distinction:** the raw GitHub branch shows `main.js`, `trigger.js`, `config.json`, `project.json` at repository root. `project.json` says `"entry": "src/main.js"` and README describes them as living in `src/` in the eEVA deployment. **Check actual local filesystem and export packaging before moving or renaming anything.**

### `main.js`
- eEVA Project Studio **CommonJS** entry, `module.exports.run(context)` and `.stop(context)`. Prior platform checker rejected ESM `export` syntax.
- Initializes webcam, speech recognizer (`AudioToText`), facial analysis loop, preview/control panel, and metrics.
- `Start trial` button; no automatic independent participant workflow today. Experimenter initiates and later annotates each trial.
- Camera `context.helpers.webcam.start`, analyzer `context.helpers.biofeedback.analyzeVideo` + `getTopAUs`; OpenFace 3.0. Some helper registration entries in `project.json` were not verified and may need deployment-specific adjustment.
- Starts listening and captures the **peak AU4** during that listening window. `LISTEN_MAX_WAIT_MS=8000`, `LISTEN_SILENCE_MS=1200` after speech.
- Executes `evaluateCheckIn({aus: peak, transcript})` synchronously from `trigger.js`.
- Shows detailed `[trial_report]` (transcript, AU readings, window length/reason, flags, matched phrases and decision); logs event metrics. Does **not** ordinarily persist raw audio/video.
- When triggered, `runCheckIn()` uses `context.helpers.project.createCheckInStrategy(config.strategy).getUtterance({triggerSource: config.triggerSource, confidence: config.sampleConfidence})` and then `context.agent.speak(utterance)`. **This is NOT currently a direct LLM call and does NOT pass the actual transcript for natural contextual generation.** `config.strategy` is fixed per run. Existing strategy helper identifiers are platform-specific and were documented as possibly unverified.
- Startup checks availability of the helpers and prints diagnostics.
- `Capture AU` diagnostic tool is commented out in source; preserve it for debugging.
- `VERSION="v0.4"` documents the *frozen baseline*. New changes require a new build/version and must not retroactively alter baseline study data.

### `trigger.js`
- Browser-safe/CommonJS pure synchronous rule logic. Exports `CONFIG`, `detectFacialCue`, `detectVerbalCue`, `evaluateCheckIn`.
- `CONFIG.auThreshold=45` on the trial's **0–100** intensity scale, provisionally chosen from small AU capture dry runs; `facialAUs=["4"]`.
- Verbal detector searches a static list with case-insensitive, whole-phrase regex. Phrases include stressed, overwhelmed, frustrated, worried, anxious, upset, struggling, having a hard time, rough/difficult week, exhausted, under pressure, depressed, etc. There is a harmless duplicate `anxious` entry.
- Limitations: `"I'm not stressed"` falsely matches; synonyms/paraphrases can be missed; word matching is not semantic context understanding.
- `evaluateCheckIn` returns `facialCue`, `verbalCue`, `matchedAUs`, `matchedPhrases`, `shouldTrigger`.

### `config.json`
```
{
  "strategies": [
    "explicit_provides_space",
    "explicit_reduces_space",
    "nonexplicit_provides_space",
    "nonexplicit_reduces_space"
  ],
  "strategy": "nonexplicit_provides_space",
  "triggerSource": "facial+verbal",
  "sampleConfidence": 0.8,
  "biofeedbackEngine": "openface3"
}
```
- `sampleConfidence=0.8` is a **placeholder**, not observed model confidence. Do not report it as calibrated.

### Other repository documentation
- `README.md`: research context, baseline architecture, frozen version, deferred phases and study plan.
- `BASELINE_PROTOCOL.md`: controlled, experimenter-led baseline setup and scoring.
- `TEST_SCENARIOS.md`: 20 task cards; 5 examples for each input-cue condition.
- `TRIAL_PROCEDURE.md`; `AU_SELECTION_RATIONALE.md`; `project.json`.
- The README on the branch contains **stale** status statements implying no counted trials had yet been collected; in later team reports, **12 logged baseline trials** were reported and additional trials were carried out. Do not erase or invalidate them based on README status. Confirm latest sample counts against actual user/partner trial workbook.

## 4. Existing baseline task conditions (NOT the four new videos)

| ID | Facial pose | Verbal cue | Baseline expected check-in | Example line |
|---|---|---|---|---|
| A | AU4 frown | Concern present | Yes | “I'm really stressed about my exams.” |
| B | AU4 frown | No concern | No | “I'm going to class tomorrow.” |
| C | Relaxed | Concern present | No (by experimental AND rule) | “I'm feeling stressed today.” |
| D | Relaxed | No concern | No | “I'm doing pretty well today.” |

Baseline experiment focused on confusion matrix, precision, recall, F1, accuracy, and false-trigger rates. This **does not** establish which empathetic wording users prefer. Condition C is especially a limitation: a human might reasonably check in despite a neutral face.

Baseline standardized task cards: AU4 = lower and draw brows together; relaxed = no brow lowering. Speech begins shortly after trial starts. No mouth AU measured. Test window peaks and STT transcription are displayed in the report. Baseline script and metrics are frozen separately.

## 5. Features to build NOW, prioritized

### P0 — Four controllable, reproducible check-in strategies for recording

Implement a *new experimental mode/version* with a clearly visible **strategy selector** and optional **recording/demo mode**. Four selectable IDs must correspond to:
1. `explicit_provides_space`
2. `explicit_reduces_space`
3. `nonexplicit_provides_space`
4. `nonexplicit_reduces_space`

Keep one controlled stimulus *identical* across the four vignette recordings: e.g. participant makes brow-lowering AU4 expression and says **“I'm really stressed about my exams.”** The trigger should activate in each recording. Give the agent an appropriate strategy-constrained response. Log and display selected strategy and final utterance. For actual video recordings, label condition IDs and filenames. Avoid displaying experiment condition labels/expected result to the eventual survey participant if that may bias ratings.

**Research validity:** the only experimental manipulation across videos should ideally be the check-in response strategy. Keep same character/agent, camera framing, human line, facial behavior, response timing where possible, voice, background and subsequent interaction. Four recordings captured separately from a live system may accidentally vary in the human stimulus: offer a reproducible recording demo using a fixed transcript and **clearly marked synthetic AU4** (not misrepresented as a live recognition result) OR use a single recorded real stimulus paired with different system responses if the instructor permits. Record whether each clip is live or simulated. No undisclosed fabrication of trigger telemetry or evidence.

Avoid relying on the LLM to randomly choose the strategy during evaluation: **the selected experimental condition determines the strategy**, and the LLM generates wording constrained by that strategy. A separate optional *automatic strategy selection* feature may be explored for the final full project, but it would confound the user study unless held fixed/logged.

### P1 — Contextual LLM check-in generation

Use a supported eEVA LLM integration if available; **investigate/verify exact helper** (historically `context.llm.generate(prompt)` was mentioned during earlier experimentation, but it is **NOT used in the inspected current `main.js`**, and availability/signature must be checked). Do **not** invent methods. Do not ship client-side secret API keys or arbitrary browser requests to a private API. If eEVA LLM helpers are unavailable, implement a documented, explicit fallback using locally defined strategy templates or the existing `createCheckInStrategy`, not pretend the output was generated by an LLM.

Prompt inputs: exact transcript, the fact that an AU4 cue crossed threshold (not a diagnosed emotion), chosen strategy ID and clear operational strategy definition, optional non-sensitive context. Output: brief natural-language empathetic check-in, normally 1–2 sentences, appropriate to the selected VR-CoDES-P category. Avoid ungrounded emotion certainty, diagnosing mental illness, treating AU4 as proof of sadness, or pressuring the participant to reveal more. Keep generated utterance length/verbosity comparable across conditions where possible; surface the exact text in UI/log and speak with `context.agent.speak`.

Add sane timeout/error handling; sanitize/validate text, avoid exposing raw user information in persistent logs; do not show fake confidence. Use conservative prompt behavior if transcript has adversarial or unrelated content. Make trial re-entrancy impossible and retain `stop()` cleanup.

### P2 — LLM-based semantic verbal cue detection (optional enhancement, preserve baseline)

Add an **async** verbal concern classifier for new experimental mode (not frozen `trigger.js` baseline). Instead of merely checking keywords, ask LLM whether the transcript **actually communicates a personal concern, distress, difficulty or need for support** in its context. It should handle:
- affirmatives: “I'm stressed about my exams”; “I don't think I can keep up”; “I've had a really difficult week” => concern
- negation: “I'm not stressed anymore”; “I'm not worried” => generally not concern
- neutral mentions: “We're discussing stress in class” => generally not a personal concern
- neutral/positive: “I finished my homework”; “I'm doing pretty well” => no concern
- subtle paraphrases: “Everything is piling up, and I can't catch a break” => likely concern
- ambiguous utterances => signal ambiguity rather than overconfidently claiming a cue.

Return stable JSON with validated fields e.g. `{verbalCue:boolean, type:"concern"|"cue"|"none"|"uncertain", rationaleShort:string}`; **VR-CoDES category must not be falsely claimed validated by the classifier**. If model response is malformed or unavailable, fall back to the original static matcher **and report fallback mode**; alternatively mark `unknown` and fail closed according to agreed policy. Decide and document deterministic behavior. Avoid unbounded retry, model calls on empty transcripts, and treating a model-generated confidence as empirically calibrated. Preserve fixed AU4 threshold and strict **`facialCue && verbalCue`** gate for the new evaluation mode unless separately approved as an intentional new condition; log whichever verbal detection source was used (`llm`, `keywords_fallback`, etc.). Do not silently change the definition of baseline labels or compare new results against frozen baseline as if equivalent.

Performance: classifier should run **once after speech ends**, not per AU frame or per partial STT update. Generate check-in only after classifier says yes and facial cue is present. Consider early threshold-gate skip for unnecessary LLM calls, without altering reported data.

### P3 — UX to make screen-recorded scenarios easy to produce

- Provide a clean, legible panel: current mode, strategy selection, camera/STT availability, transcript, AU4 peak and threshold, verbal classification source, final trigger decision, generated check-in and status/error.
- Reliable “Start scenario/trial” control; select one strategy and run; allow repeating a scenario to capture a usable recording. Optional fixed-demo mode can reuse an identical transcript/AU fixture **with explicit `DEMO/SIMULATED` identification**; do not fold simulated samples into counted real-user trial stats.
- Agent should clearly speak the generated line, and user should be able to screen-record in eEVA. Recommend a filename scheme: `strategy_01_explicit_provides_space.mp4` etc. Actual video export may require screen-recording externally; only implement media saving if legitimate platform APIs exist.
- Capture generated utterances plus conditions and version in a privacy-respecting record for reproducibility. Ideally let operator **approve/freeze four exact utterances** for the published vignette recordings, with separate documented capture metadata. This is especially important if LLM output drifts between recordings.
- Provide a fallback if STT/mic fails, such as a *clearly labeled demo transcript input*, instead of accidentally comparing a missed recognition trial with a successful one.

### P4 — Unit and integration tests

Make tests runnable without eEVA for the pure functions and stub platform interactions. At minimum:
- threshold boundary 44.9/45/45.1; no AU4; malformed/missing values;
- the four baseline trigger conditions still pass frozen-rule regression tests;
- concern semantics including negation, paraphrase, non-personal mention, positive status (with mocked model response);
- malformed JSON/timeout/API rejection => safe, documented fallback;
- each strategy ID maps to its correct prompt instruction, no arbitrary model-chosen condition;
- no response spoken for non-trigger in new mode;
- correct logs indicating detector and generation modes, version, actual versus simulated inputs;
- multiple clicks and stop/error cleanup;
- eEVA-specific helpers mocked accurately where feasible.

## 6. Four proposed video vignette designs

The same participant setup, wording, AU4 cue, video framing and duration should be used for all four. **All four have both cues and trigger check-in.** Distinguish them by their strategy response, grounded in VR-CoDES-P definitions rather than swapping in arbitrary empathy advice. **The sample responses below are placeholders for discussion and should be checked against the framework before final recording.**

**Common stimulus:** a student visibly lowers brows while saying, “I'm really stressed about my exams.” eEVA detects the combined cue and responds.

1. `explicit_provides_space`: explicitly acknowledges the expressed concern and invites the student to tell more. Illustrative: “You mentioned feeling stressed about your exams. Would you like to tell me more about what's weighing on you?”
2. `explicit_reduces_space`: explicitly acknowledges/addresses the concern but does not open further exploration. Illustrative: “You said your exams are stressful. Let's focus on getting through the next task.” *Must verify whether this phrasing actually fits VR-CoDES-P in the study's coding scheme.*
3. `nonexplicit_provides_space`: invites the student to elaborate without explicitly naming the emotion/concern. Illustrative: “Could you tell me a little more about what's been happening?”
4. `nonexplicit_reduces_space`: keeps conversation moving without explicit emotional acknowledgment or invitation to elaborate. Illustrative: “Okay. Let's continue with the next part.” *May be intentionally perceived as less empathetic, but check study ethics and category definitions.*

Prefer controlling message length, tone, expressive animation and voice across clips; do not artificially improve one arm with a more polished voice or a longer response. Preserve exact lines and timestamps in a `VIGNETTE_RECORDING_PLAN.md` file. If filmed with a real face/voice, obtain participant/actor consent consistent with institution guidance; do not publicly distribute recordings without appropriate permission.

### Survey design warning

There is a tension between **four candidate strategy vignettes** and the professor's explicit **“two versions and both questionnaires”** limit. Building four candidate clips is fine; deploying all four in one participant session may require revised counterbalancing and protocol approval. Prepare for either:
- 2 selected videos, AB/BA counterbalance, with PETS-based ratings after each; or
- 4 videos, balanced orders (four-order Latin square as a minimum if each person sees all four, with careful consideration of sequence/carryover effects) and a brief identical questionnaire after each. This must still fit <=15 min and align with instructor expectations.

## 7. Suggested implementation structure (adapt to repository)

Keep existing `trigger.js` (baseline), `BASELINE_PROTOCOL.md`, and trial logs unchanged. Proposed components, names flexible:

- `llmAdapter.js` — audited wrapper around verified available eEVA LLM API, timeout/validation and fallback markers.
- `verbalClassifier.js` — pure prompt/response parser + async concern classification with injected LLM method; deterministic fallback behavior.
- `strategyPrompts.js` — four operationally distinct strategy constraints, template alternatives, generation output validation.
- `main.js` — experimental mode integration with async orchestration, strategy selector, visible diagnostics and logs. Keep CommonJS and browser-safe code; match eEVA packaging rules.
- `tests/...` — no-network regression and mock tests.
- `VIGNETTE_RECORDING_PLAN.md` and `USER_EVAL_IMPLEMENTATION.md` — operator instructions, recorded fixed scripts, technical requirements and study cautions.

**Note:** these are requested artifacts, not files that currently exist.

## 8. Prior technical difficulties worth avoiding

- Earlier Azure Speech STT setup returned HTTP 401 (key/endpoint problem); a temporary on-screen keyboard / manual text input was used during experimentation. Current baseline uses `AudioToText` with a possible `context.speech.listenOnce` fallback (verify at runtime). Do not assume all STT issues are fixed on other participant devices.
- PyFeat's AU7 was noisy and unreliable; OpenFace 3.0 AU4 is now the chosen analyzer.
- AU4 observed scales changed between older experiments and OpenFace readings. **Current v0.4 is 0–100, threshold 45; do not use historical 0.2 or 0.3 values.**
- `project.json` contains helper registration entries that may be unverified; check the real eEVA runtime and `context` helper introspection.
- `createCheckInStrategy` strategy identifiers were never guaranteed to match platform's accepted names; if unavailable, a self-contained prompt/template strategy layer is preferable for the new experimental mode. Do not break the baseline helper by assumption.
- `main.js` currently displays a trial report and uses a fixed strategy. It may be tested in eEVA, but **no LLM integration is confirmed as currently working**.

## 9. Exact expected Claude Code workflow

1. **Audit** tree, version, branch, current source files, all docs, any tests, and deployment packaging. State what is implemented versus incomplete. Confirm no uncommitted changes will be overwritten.
2. **Design the smallest safe change** that supports selection of all four response strategies and generation of an appropriate response. Reuse platform capabilities if verified.
3. **Implement P0–P1 first** with tests and an explicit fallback. Deliver a working path to record each of the four responses.
4. **Implement P2** semantic LLM verbal classifier, preserving strict AND trigger, with robust no-LLM fallback and transparent diagnostics.
5. **Implement P3** recording conveniences and the vignette capture plan; support consistent source stimulus.
6. Run local tests. Report unverified eEVA dependencies with a precise smoke-test checklist: webcam permission, analyzer sample and AU4 threshold, mic/STT transcript, successful LLM response, text-to-speech, strategy switching, four repeatable recorded outputs, and no-trigger branch.
7. **Do not claim on-platform functionality without testing it on sage.cs.fiu.edu.** Give user exact deployment/import instructions and any necessary eEVA helper group changes. Never commit secrets or original consent/media files to public repository.
8. Summarize changed files, tests, and residual risks, especially whether true semantic classification and generation used an LLM or fallback.

## 10. Definition of done for Thursday demo

- Four distinct, documented VR-CoDES-P-inspired strategy options can be selected.
- For the same scripted concerning utterance + measured or **explicitly simulated** AU4 cue, system check-in activates under the new mode.
- Response wording reflects the selected strategy; it is shown on screen and spoken by eEVA or a clearly identified documented fallback.
- Videos can be captured, each labeled by strategy ID and showing the same situation; any simulated portions are disclosed to research team and instructor as needed.
- For a neutral utterance or missing facial cue, no check-in occurs under the AND gate.
- LLM-based semantic detection, if available, handles negation and paraphrases; otherwise the fallback is clearly visible and documented.
- No changes alter the frozen v0.4 baseline results or their original code without a separate version.
- Evaluation team can embed candidate videos into Qualtrics with an appropriate counterbalanced order, collect response ratings, and time the full experience <=15 minutes. **Do not pretend this survey has already been constructed.**

## 11. Ready-to-paste task message after Claude Code reads this file

> Read `SIA_CLAUDE_CODE_CONTEXT.md` and audit the repository on `baseline-v0.4-with-outputs`. Create a new feature branch without modifying the frozen baseline. First implement selectable VR-CoDES-P check-in strategies with real context-aware LLM generation using an actually supported eEVA API, with a transparent template fallback, so I can record four matching video vignettes by Nov 12. Then add an optional asynchronous LLM verbal concern detector that understands negation/paraphrase and retains the AU4+verbal AND gate. Preserve CommonJS/browser compatibility, add tests, clear demo versus live labels, helpful UI/metrics, and a recording guide. Do not invent platform APIs; identify any eEVA-dependent checks I must run manually. Show changed files and validation results.

---

### Sources to check in local repo

- `README.md`
- `main.js`, `trigger.js`, `config.json`, `project.json`
- `BASELINE_PROTOCOL.md`, `TEST_SCENARIOS.md`, `TRIAL_PROCEDURE.md`, `AU_SELECTION_RATIONALE.md`
- Latest trial log or more recent material, if present locally, supersedes README's stale participant count/status.
