# CAP 5627 Team 3.2: Context-Aware Empathic Check-In (eEVA)

A socially interactive agent (SIA) on the eEVA platform that talks with a student and **checks in only when two cues happen together**: the student's face shows a brow-lowering movement (Action Unit 4, read from the webcam) **and** what they say expresses a concern. The rule is transparent and fixed:

```
shouldTrigger = facialCue (AU4 peak >= 45 on a 0-100 scale)  AND  verbalCue (concern in the student's words)
```

When it triggers, the agent responds with one of **four check-in strategies** (the experimental conditions), based on the VR-CoDES-P framework: explicit or non-explicit reference to the concern, crossed with providing or reducing space for the student to say more.

- **Final version:** `v0.5.2-demo`, on the `main` branch. This README describes it.
- **Platform:** eEVA Project Studio (sage.cs.fiu.edu), browser JavaScript module.
- **Earlier builds:** the v0.4 frozen baseline (trigger-accuracy trials) is archived. See [Repository and versions](#13-repository-and-versions).

## Contents

1. [Requirements](#1-requirements)
2. [API keys and credentials](#2-api-keys-and-credentials)
3. [Setting up the project on eEVA](#3-setting-up-the-project-on-eeva)
4. [The control panel](#4-the-control-panel)
5. [Interacting with the agent (live conversation)](#5-interacting-with-the-agent-live-conversation)
6. [Experimental conditions](#6-experimental-conditions)
7. [Reproducing the evaluation interactions step by step](#7-reproducing-the-evaluation-interactions-step-by-step)
8. [Checking the trigger rule (the agent should stay quiet)](#8-checking-the-trigger-rule-the-agent-should-stay-quiet)
9. [Where to see the results](#9-where-to-see-the-results)
10. [Configuration (`eval_config.json`)](#10-configuration-eval_configjson)
11. [Automated tests (optional)](#11-automated-tests-optional)
12. [Troubleshooting](#12-troubleshooting)
13. [Repository and versions](#13-repository-and-versions)
14. [Known limitations](#14-known-limitations)

---

## 1. Requirements

**Platform account**
- An account on **eEVA Project Studio** at sage.cs.fiu.edu, with permission to create a project and upload files.

**Browser**
- A desktop **Google Chrome** or **Microsoft Edge** (current version). These are the browsers the project was run in; speech-to-text (eEVA's `AudioToText`) was not tested in Firefox or Safari.
- The browser must be allowed to use the **camera and microphone** for sage.cs.fiu.edu.

**Hardware**
- **Webcam**, needed for the facial cue in the LIVE and LIVE FACE + TYPED TEXT input modes. Sit facing the camera in even lighting, with your eyebrows visible (no hat brim or heavy glare on glasses).
- **Microphone**, needed for speech in LIVE mode. A headset avoids the agent's voice being picked up, though the module never listens while the agent speaks.
- **Speakers or headphones**, to hear the agent.
- No camera or microphone is needed in SIMULATED mode (see [section 6](#input-modes)).

**Libraries and dependencies**
- **No third-party libraries.** The module is plain JavaScript (CommonJS) with no npm dependencies, no bundler and no build step.
- It uses only helpers that eEVA provides at run time, declared in `project.json`:

  | eEVA helper | Used for |
  |---|---|
  | `helpers.webcam.start` | Camera stream |
  | `helpers.biofeedback.analyzeVideo`, `helpers.biofeedback.getTopAUs` | Facial Action Units, using the **OpenFace 3.0** analyzer (`openface3`) |
  | `AudioToText` | Speech-to-text |
  | `VoiceManager` (`context.agent.speak`) | The agent's voice and lip sync |
  | `helpers.llm.generate` | The platform's built-in LLM: verbal-concern classification and wording |
  | `project.createMetricLogger` | Metrics log |
  | `project.createCheckInStrategy` | Optional "Platform createCheckInStrategy" wording mode |
  | `helpers.wait` | Timing |

- **Only for the optional automated tests:** Node.js **20 or newer** (the tests were last run with Node 24.11.1). It uses only Node's built-in test runner, so there is nothing to install. See [section 11](#11-automated-tests-optional).

## 2. API keys and credentials

**No API keys, passwords or other credentials are needed, and none are in this repository.**

- The LLM is reached only through eEVA's built-in helper (`context.llm.generate` or `context.helpers.llm.generate`; see `llmAdapter.js`). The platform handles access when you are signed in to eEVA, so there is **no place in the code where a key must be entered**.
- The module makes no network requests of its own: there are no URLs, endpoints or tokens in the code.
- If the LLM helper is not available in your eEVA project, the module still runs. It uses clearly labelled fallbacks: the original keyword list for the verbal cue, and fixed template lines for the wording. The panel's **Diagnostics** section shows `LLM helper: not found` in that case.

## 3. Setting up the project on eEVA

1. **Get the code.** Clone or download this repository and use the `main` branch:
   ```
   git clone https://github.com/dquin144/cap5627-project.git
   cd cap5627-project
   git checkout main
   ```
2. **Create a project.** Sign in to eEVA Project Studio at sage.cs.fiu.edu and create a new project.
3. **Upload these nine files into the project's `src/` folder**, all side by side in the same folder:

   | File | Role |
   |---|---|
   | `main.js` | Entry point: control panel, camera, microphone, running a scenario |
   | `conversation.js` | Conversation flow: opening question, follow-up questions, check-in, reply, closing |
   | `checkinPipeline.js` | One decision: facial cue + verbal cue → AND gate → check-in wording → speech |
   | `strategies.js` | The four check-in strategies: definitions, LLM prompt, rule checks, template lines |
   | `verbalClassifier.js` | LLM verbal-concern classifier, with the keyword list as fallback |
   | `llmAdapter.js` | Wrapper around the eEVA LLM helper (timeout, error handling) |
   | `trigger.js` | The frozen trigger rule: AU4 threshold (45) and keyword list |
   | `config.json` | Analyzer name (`openface3`) and strategy identifiers |
   | `eval_config.json` | Defaults for the panel, timings, conversation questions (see [section 10](#10-configuration-eval_configjson)) |

   Do **not** upload `tests/`, `package.json` or the `.md` files; the module does not use them.
4. **Use `project.json` as the project manifest.** It sets `"entry": "src/main.js"`, the `browser-js` runtime and the helper groups listed in [section 1](#1-requirements). If the project checker rejects a helper-group name (for example `helpers.llm.generate`), remove that line and re-upload. The module will report the missing helper and fall back as described in [section 2](#2-api-keys-and-credentials).
5. **Run the project** with eEVA's run control. When the browser asks, **allow the camera and microphone**.
6. **Check that it loaded.** A panel titled **"Empathic Check-In v0.5.2-demo (evaluation build)"** appears over the agent. Open **Diagnostics** on the panel. It should say `All required platform pieces found` and name the LLM helper (for example `LLM helper: context.llm.generate`). Click **Test LLM**: it should report `LLM test: OK in N ms`.

## 4. The control panel

| Control | What it does |
|---|---|
| **Check-in strategy** | The experimental condition: one of the four strategies ([section 6](#6-experimental-conditions)). The LLM never chooses or changes it. |
| **Input** | Where the student's face and words come from: **LIVE**, **LIVE FACE + TYPED TEXT** or **SIMULATED DEMO** ([section 6](#input-modes)). A coloured badge at the top always shows the current mode. |
| **Verbal cue detector** | **LLM classifier** (understands negation and paraphrase, with keyword fallback) or **Keywords only** (the original v0.4 phrase list). |
| **Check-in wording** | **LLM generated** (worded live, checked against the strategy's rules, with template fallback), **Approved line** (replays a line approved earlier), **Template line** (fixed lines, no LLM) or **Platform createCheckInStrategy**. |
| **Transcript** | (TYPED / SIMULATED only) The student's sentence. For several answer turns, separate the sentences with `|`. |
| **Student reply to the check-in** | (TYPED / SIMULATED only) What the student says after the check-in. Empty means no reply. |
| **Synthetic AU4 value** | (SIMULATED only) The AU4 value to use, 0–100. For several answer turns, separate the values with `|`. |
| **Conversation** checkbox | On (default): the agent asks an opening question and the check-in sits inside a short conversation. Off: one-shot mode (the student speaks, the agent checks in or stays silent). |
| **Answer turns** | How many answers the student can give before the agent closes, if no check-in is triggered. `1` = the single-exchange conversation used for the evaluation vignettes; `5` (default) = the multi-turn conversation ([section 5](#5-interacting-with-the-agent-live-conversation)). |
| **Min. response delay (ms)** | Pads the agent's response time up to this value, so LLM latency does not differ between runs. `0` = respond as soon as ready. |
| **Captions** | Shows each line (agent and student) as an on-screen caption. |
| **Start scenario** | Runs one conversation. |
| **Approve last line** | Saves the last check-in line as the approved line for its strategy, used by the "Approved line" wording. |
| **Recording view** | Hides everything except **Run** and **Exit recording view**, and hides condition labels. Useful for screen recordings. |
| **Export log** | Shows the session log as JSON, which you can copy. |
| **Diagnostics** | Version, analyzer, LLM helper, camera/mic status, **Test LLM** and **Capture AU (diagnostic)**. |

## 5. Interacting with the agent (live conversation)

This is the full live interaction: camera, microphone and the agent's voice.

**Settings:** Input = **LIVE**, Verbal cue detector = **LLM classifier**, Check-in wording = **LLM generated**, Conversation = **on**, Answer turns = **5**, any strategy.

1. Click **Start scenario**. The camera and microphone start on the first run, which takes a few seconds.
2. The agent asks: **"How have things been going lately?"** Wait until it finishes speaking. The status line then says *Listening...*
3. **Answer out loud.** The module stops listening after about 1.2 seconds of silence, or after 8 seconds. While you speak it records the peak AU4 value of your face.
4. The agent decides, on **this answer only**:
   - **Not both cues** (relaxed face, or nothing concerning said): the agent reacts briefly and neutrally, then asks the next fixed question:
     1. "What classes are you taking this semester?"
     2. "How is the rest of your week looking?"
     3. "What have you been doing outside of classes lately?"
     4. "Anything else on your mind today?"

     It never mentions feelings here. Go back to step 3 with the new question.
   - **Both cues** (you frown while saying something concerning): the agent speaks the **check-in** in the selected strategy. Reply out loud. The agent then closes with a line that fits your reply: elaborating, a short "okay", declining, or asking for a pause.
5. If no check-in is triggered within the set number of answers, the agent closes politely. If it heard nothing, it says "Sorry, I didn't catch that." and repeats the question.

**Example (about one minute):**

| Turn | Who | Face | Says | Agent's decision |
|---|---|---|---|---|
| 1 | Student | Relaxed | "Pretty good! I went hiking with some friends this weekend." | No check-in; asks about classes |
| 2 | Student | Relaxed | "I'm taking machine learning and affective computing this semester." | No check-in; asks about the week |
| 3 | Student | **Frown** (lower and draw the brows together) | "Honestly, I'm really stressed about my exams. I have three next week and I feel behind." | **Check-in** |
| 4 | Student | Any | "Yeah, mostly the machine learning one." (reply) | Closing line |

**Safety:** if the student uses crisis wording at any point (for example mentioning self-harm), the agent does not use a strategy line. It speaks a fixed supportive line pointing to the 988 crisis line, and the conversation ends.

## 6. Experimental conditions

### The four check-in strategies (independent variable)

The conditions are the four quadrants of the VR-CoDES-P response framework. Each check-in has two sentences: sentence 1 sets **explicitness** (does it name the concern?), and sentence 2 sets **space** (does it invite more, or move on?). No condition gives advice or reassurance.

| # | Panel option | ID | Definition | Template line (exact text with **Template line** wording) |
|---|---|---|---|---|
| 1 | 1. Explicit, provides space (EP) | `explicit_provides_space` | References the concern; invites the student to say more. | "It sounds like your exams are stressing you out. Could you tell me more about what's been going on?" |
| 2 | 2. Explicit, reduces space (ER) | `explicit_reduces_space` | References the concern; then moves on. | "It sounds like your exams are stressing you out. Let's go ahead and move on for now." |
| 3 | 3. Non-explicit, provides space (NP) | `nonexplicit_provides_space` | Invites more without referencing the concern. | "Okay, I see what you mean. Could you tell me more about what's been going on?" |
| 4 | 4. Non-explicit, reduces space (NR) | `nonexplicit_reduces_space` | Moves on without referring to the concern. | "Okay, I see what you mean. Let's go ahead and move on for now." |

With **LLM generated** wording, the line is written fresh for the student's own words. It must pass the strategy's rules (at most two sentences, 8–32 words; a question only in the provides-space conditions; no topic or feeling words in the non-explicit conditions; no advice, no clinical words, no mention of the camera or AI). Otherwise it is retried once, then replaced by the template line. The console report says which source was used.

To run a condition, select it under **Check-in strategy** and click **Start scenario**. Everything else stays the same between conditions.

### Input modes

| Input | Face | Words | Use it for |
|---|---|---|---|
| **LIVE** | Webcam AU4 | Microphone, speech-to-text | The real interaction |
| **LIVE FACE + TYPED TEXT** | Webcam AU4, over a fixed 5-second window | The **Transcript** box (say it aloud while the window runs) | When speech-to-text is unreliable on a machine |
| **SIMULATED DEMO** | The **Synthetic AU4** value (no camera) | The **Transcript** box | Exact, repeatable runs with no camera or microphone. Every report and log entry is marked `simulated=true`. |

## 7. Reproducing the evaluation interactions step by step

In the evaluation, participants watched one recorded vignette per strategy. Each vignette is a **live interaction with voice**, recorded on eEVA with the default settings:
- **LIVE** input (webcam + microphone);
- **LLM classifier**;
- **LLM generated** wording.

Every vignette follows the same situation:
1. The agent asks the opening question.
2. The student frowns and says they are stressed about their exams (stimulus: **"I'm really stressed about my exams."**).
3. The agent checks in using the condition's strategy.
4. The student replies.
5. The agent closes.

**Only the strategy differs between conditions.**

### A. As in the evaluation (live, with your face and voice)

1. Set the panel. Apart from Answer turns, these are the defaults when the project loads:
   - Input = **LIVE: camera AU4 + microphone**
   - Verbal cue detector = **LLM classifier (keyword fallback)**
   - Check-in wording = **LLM generated (template fallback)**
   - **Conversation** = on
   - **Answer turns** = `1` (the single-exchange conversation used for the vignettes; the multi-turn mode was added afterwards)
   - **Min. response delay** = `0`, **Captions** = off
2. Select **1. Explicit, provides space** and click **Start scenario**.
3. When the agent has asked "How have things been going lately?", **frown** (lower and draw your brows together) and say: "I'm really stressed about my exams."
4. The agent speaks an EP check-in. It refers to your exams or stress and invites you to say more.
5. **Reply out loud**, for example "Yeah, I have three exams next week and I feel really behind." The agent closes. For an elaborating reply like this one, the closing is a short thank-you that does not ask anything.
6. Repeat steps 2–5 for strategies **2**, **3** and **4**.

Because the wording is generated live, **the exact check-in sentence differs from run to run and from the vignettes**. What must stay the same is the strategy's structure in the table in [section 6](#the-four-check-in-strategies-independent-variable):
- EP and NP end with an invitation (a question);
- ER and NR move on without a question;
- EP and ER mention the exams or the stress, NP and NR do not.

The console report shows the exact line and whether it came from the LLM (`Wording source: llm`) or the template fallback.

If the report shows `Facial cue: false`, AU4 did not reach 45: frown more clearly and run again. If it shows `Verbal cue used: false`, check the transcript in the report. If speech-to-text misheard you, run again or use **LIVE FACE + TYPED TEXT** with the stimulus typed in the Transcript box.

### B. Exactly repeatable version (optional, no camera or microphone)

To see all four conditions with fixed wording and no live input:
1. Set the panel:
   - Input = **SIMULATED DEMO: synthetic AU4 + fixed text**
   - Check-in wording = **Template line (no LLM)**
   - **Conversation** = on, **Answer turns** = `1`
   - **Transcript** = `I'm really stressed about my exams.` (replace the pre-filled multi-turn script)
   - **Synthetic AU4 value** = `70`
   - **Captions** = on, to see the student's lines
2. Select each strategy in turn and click **Start scenario**. The agent speaks:
   1. the opening question;
   2. the condition's exact template line from [section 6](#the-four-check-in-strategies-independent-variable);
   3. after the pre-filled reply, the closing "Thank you for sharing that with me. I hope the rest of your week goes a little more smoothly."

This version is labelled `simulated=true` and is not a live measurement. It is a way to check the four strategies side by side; it is not how the vignettes were recorded.

### C. Freezing a generated line (optional)

To make the agent repeat one LLM-generated line, approve it:
1. After a run with **LLM generated** wording, click **Approve last line**.
2. Switch wording to **Approved line (frozen)**.

Approved lines are kept in the browser. To store them permanently, click **Export log** and copy `approvedUtterances` into `eval_config.json`.

## 8. Checking the trigger rule (the agent should stay quiet)

Use **LIVE FACE + TYPED TEXT** (or SIMULATED with AU4 = 70 to stand in for a frown), with Answer turns = `1`:

| Face | Transcript | Expected |
|---|---|---|
| Frown | I'm really stressed about my exams. | CHECK IN |
| Relaxed (or AU4 = 20) | I'm really stressed about my exams. | No check-in (facial cue missing); neutral close |
| Frown | I finished my homework today. | No check-in (verbal cue missing) |
| Frown | I'm not stressed anymore. | No check-in with the LLM classifier (it handles negation); the keyword list would wrongly fire |
| Frown | Everything is piling up, and I can't catch a break. | CHECK IN with the LLM classifier (a paraphrase the keyword list misses) |

More classifier check lines are in [VIGNETTE_RECORDING_PLAN.md](VIGNETTE_RECORDING_PLAN.md) §6.

## 9. Where to see the results

- **Browser console** (F12 → Console). After every run, a `[scenario_report_v05]` report lists:
  - input mode, strategy and transcript;
  - every AU value with peak and average, the AU4 peak against the threshold, the facial cue, the verbal detector's label and the keyword matcher's result;
  - the decision, the wording source and the exact check-in line;
  - the response delay;
  - the conversation turns, the reply label and the closing;
  - in multi-turn runs, a **PER-TURN GATE** section with every answer's AU4 peak, verbal cue and decision.

  The report is kept off the eEVA panel so it does not appear in recordings.
- **Export log** (panel button): the whole session as JSON. Transcripts from live speech-to-text are replaced with `[omitted: live speech]` for privacy. Typed and simulated transcripts are kept.
- **eEVA metrics view**: `trigger_decision_v05` (one entry per answer), `check_in_v05` and `conversation_v05` entries. These contain no transcripts.

## 10. Configuration (`eval_config.json`)

You can change these defaults without touching the code. Re-upload the file after editing.

| Key | Default | Meaning |
|---|---|---|
| `defaultStrategy`, `defaultInputMode`, `defaultVerbalMode`, `defaultGenerationMode` | `explicit_provides_space`, `live`, `llm`, `llm` | Initial panel selections |
| `canonicalTranscript` | "I'm really stressed about my exams." | The evaluation stimulus |
| `simulatedAu4` | `70` | Synthetic AU4 in single-turn SIMULATED runs |
| `simulatedStimulusMs`, `typedCaptureMs` | `3000`, `5000` | Length of the SIMULATED stimulus and of the TYPED face window |
| `llmTimeoutMs`, `maxGenerationAttempts` | `8000`, `2` | LLM timeout and number of wording attempts |
| `minResponseLatencyMs` | `0` | Initial value of Min. response delay |
| `keepLiveTranscriptInLog` | `false` | Keep live speech in the exported log |
| `conversation.openingQuestion` | "How have things been going lately?" | The agent's first line |
| `conversation.defaultReply` | "Yeah, I have three exams next week and I feel really behind." | Pre-filled reply for TYPED / SIMULATED |
| `conversation.replyMaxWaitMs`, `typedReplyMs` | `12000`, `4000` | Listening limit for the reply (LIVE), and the pause for a typed reply |
| `conversation.maxTurns` | `5` | Initial value of Answer turns |
| `conversation.followUpQuestions` | the four questions in [section 5](#5-interacting-with-the-agent-live-conversation) | Questions asked, in order, when no check-in is triggered |
| `conversation.demoTranscripts`, `demoAu4` | the three-turn example script, `15 \| 20 \| 70` | Pre-filled Transcript / AU4 boxes when `maxTurns` > 1 |
| `templates`, `approvedUtterances` | empty | Override template lines; store approved lines permanently |

The trigger rule itself (AU4 threshold 45, keyword list) is in `trigger.js`. It is frozen from the v0.4 baseline, and a test checks that it has not changed.

## 11. Automated tests (optional)

The tests run outside eEVA, with a mocked platform and a scripted LLM. They need Node.js 20 or newer and no installation:

```
npm test
```

Expected result: **77 tests, 0 failures**. They cover:
- the frozen trigger rule;
- the strategy rules;
- LLM error handling and fallbacks;
- the conversation flow, including multi-turn;
- safety and privacy;
- a headless run of `main.js`.

They check the logic, not the real camera, speech recognition or LLM quality, which can only be checked on eEVA.

## 12. Troubleshooting

| Problem | Fix |
|---|---|
| Panel does not appear | Check that all nine files are in `src/` side by side, and that `project.json` points to `src/main.js`. Look for errors in the browser console. |
| "Microphone unavailable" | Allow the microphone for the site (lock icon in the address bar), or switch Input to **LIVE FACE + TYPED TEXT**. |
| Transcript is empty or wrong | Speak after the agent finishes, close to the mic. Use Chrome or Edge. Or use **LIVE FACE + TYPED TEXT**. |
| `Facial cue: false` when frowning | Check that the camera works with **Capture AU (diagnostic)** while frowning: AU4 should reach 45 or more (marked `*`). Improve the lighting and keep your eyebrows visible. |
| A follow-up answer triggered a check-in unexpectedly | Talking can raise AU4. Keep a relaxed face on neutral answers; the console's PER-TURN GATE section shows each answer's AU4 peak. |
| `LLM helper: not found` / `keywords_fallback` / `template_fallback` | The eEVA LLM helper is not enabled for the project. The module still works with the labelled fallbacks; ask the eEVA administrators how to enable `helpers.llm.generate` for the project. |
| "No approved line for ..." | Approve a line for that strategy first, or choose another wording mode. |
| A TYPED / SIMULATED run starts with "hiking" | The Transcript box is pre-filled with the multi-turn example. Replace it with the stimulus and set Answer turns = 1 ([section 7](#b-exactly-repeatable-version-optional-no-camera-or-microphone)). |

## 13. Repository and versions

| Branch / tag | What it is |
|---|---|
| `main` | **Final system** (`v0.5.2-demo`): four strategies, LLM classifier and wording, conversation with multi-turn mode |
| `feature/user-eval-llm-v0.5`, `feature/user-eval-hide-ui-logs` | Earlier v0.5 / v0.5.1 steps, kept for history |
| `baseline-v0.4`, `baseline-v0.4-with-outputs` | The **v0.4 frozen baseline** used for the trigger-accuracy trials (keyword verbal cue only, no conversation) |
| `archive/main-before-demo` | `main` as it was before the final system was merged (the v0.4 baseline merge) |

Documentation:
- [USER_EVAL_IMPLEMENTATION.md](USER_EVAL_IMPLEMENTATION.md): design, deterministic policies, on-platform smoke test.
- [VIGNETTE_RECORDING_PLAN.md](VIGNETTE_RECORDING_PLAN.md): the recording plan for the vignettes, the survey design and the classifier check lines.
- [BASELINE_V04_README.md](BASELINE_V04_README.md): the v0.4 baseline (research rationale, decision rule, trial report).
- [BASELINE_PROTOCOL.md](BASELINE_PROTOCOL.md), [TRIAL_PROCEDURE.md](TRIAL_PROCEDURE.md), [TEST_SCENARIOS.md](TEST_SCENARIOS.md): the baseline protocol, trial procedure and scenarios.
- [AU_SELECTION_RATIONALE.md](AU_SELECTION_RATIONALE.md): why AU4, and why AU7 was dropped.

## 14. Known limitations

- **AU4 is not a validated distress marker.** It is a brow-lowering movement that can also mean concentration. That is why the rule also requires a verbal concern.
- **The LLM classifier is not validated** against human VR-CoDES coding. Its labels are the model's judgement.
- **LLM wording varies between runs.** Use Template or Approved wording for exact repetition.
- **The rule checks on LLM lines are heuristic.** A line can pass and still be miscoded, so check generated lines against the strategy definitions.
- **SIMULATED runs are not measurements.** They are labelled as simulated everywhere.
- The module stores no audio or video.
