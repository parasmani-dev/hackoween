# Rover Lab

Give a simulated rover a text command, follow its camera, and inspect what it actually delivers. Rover Lab combines Webots physics, camera-guided navigation, a local operator dashboard, action replay, and native rover-POV recording.

![Rover Lab dashboard with the rover camera, recent actions, and a completed local delivery](docs/screenshots/rover-dashboard-result.jpg)

*A real local-command run: camera view, recent actions, and delivery result on the same dashboard, with zero model API calls. See [screenshot details and verification](docs/LOCAL_VERIFICATION.md).*

## Run locally

Use Windows with **Webots R2025a**, **PowerShell 7.4+**, **Python with Pillow**, and **Node.js**. CI uses Python 3.12 and Node.js 22. Pillow must be available to the interpreter used by both your terminal and the Webots controller.

```powershell
git clone --recurse-submodules https://github.com/parasmani-dev/hackoween.git
cd hackoween
python -m pip install -r agent/requirements.txt -r engine/requirements.txt
pwsh -File rover_lab/start.ps1 -WebotsExe 'C:\path\to\Webots\msys64\mingw64\bin\webots.exe'
```

Replace the executable path with your existing Webots installation. From an existing checkout, run the last two commands at its root.

Open **[Rover Lab](http://127.0.0.1:8113/)**. The launcher starts both simulators, their HTTP engines, the Scenario 1 UI service, and the dashboard. It prints process IDs and the runtime directory; keep those IDs to stop the services when finished. If ports are occupied, add `-PortOffset 100` and use the printed URL (`http://127.0.0.1:8213/` for that offset).

1. Open **Scenario 1**, keeping **Local commands · no API key** selected.
2. Enter `bring the red ball to the green zone` and click **Start local run**.
3. Follow the live front camera, observer-only spectator view, and recent actions. Read the final result, then use **Reset layout** before another run.

Local mode accepts explicit colored-object fetches and bounded movement sequences, such as `move forward 50 cm, turn left 90 degrees`. Incomplete fetches ask for missing details before starting; unsupported wording is rejected. This is a local command parser and camera controller, with no local language model. The default action budget is 50, with a hard maximum of 60. See the [supported grammar and limits](rover_lab/README.md#dual-command-modes-scenario-1).

## Dashboard and replay

| Page | What it shows |
| --- | --- |
| [Scenario 1](http://127.0.0.1:8113/scenario-1) | Typed local commands, optional Claude mode, live views, latest five actions, and run outcome |
| [Jury Demo](http://127.0.0.1:8113/jury) | Scripted blue-cylinder delivery across three layouts, judge cue swap, wrong-object evaluation, and collision rehearsal |
| [Watch Demo](http://127.0.0.1:8113/watch) | Spectator replay of saved Scenario 2 runs |

![Jury dashboard showing verified layout outcomes and Webots camera feeds](docs/screenshots/rover-jury-results.jpg)

*Scenario 2 uses scripted decisions with real Webots physics. Verdict, decision count, collisions, and layout results are operator evidence.*

![Decision replay showing the selected action and its before-and-after camera frames](docs/screenshots/rover-decision-replay.jpg)

*Replay connects a logged action to its exact camera frames. These screenshots come from the running application.*

## Architecture

```mermaid
flowchart LR
    Operator[Operator dashboard] --> Dashboard[Python dashboard and run lifecycle]
    Dashboard --> Local[Local command parser]
    Dashboard --> Agent[Vision agent: Claude or OpenAI]
    Local --> Navigation[Camera navigation and action guards]
    Agent --> Navigation
    Navigation --> Engine[HTTP engine and state machine]
    Engine --> Webots[Webots physics and rover cameras]
    Webots -->|640 x 480 decision images| Navigation
    Webots -->|Operator display feeds| Operator
    Engine --> Private[Private evaluator and native POV capture]
    Navigation --> Evidence[Numbered PNGs and steps.jsonl]
```

The simulator owns physics and object truth. The model receives only the command, allowlisted rover state, action history, camera images, and optional forward-ray depth. Private evaluator data, spectator views, and native recording frames stay outside model input. Public actions are `move`, `turn`, `pickup`, and `drop`; Start, Finish, and Reset belong to the operator. See [the shared contract](docs/CONTRACT.md).

## Model providers

Local mode needs no API key. Scenario 1's optional live UI uses **Claude Haiku 4.5** when explicitly enabled:

```powershell
# Set ANTHROPIC_API_KEY in the environment or a local, ignored .env file first.
pwsh -File rover_lab/start.ps1 -WebotsExe '<existing Webots executable>' -EnableLiveAgent
```

Then select **Claude Haiku 4.5 · live API**, set the approved decision cap, and start the run. Starting services or selecting a mode does not itself make a model request. See [live UI setup](rover_lab/README.md#claude-haiku-45-in-the-new-ui).

Both provider paths remain available in the [agent CLI](agent/README.md): Claude is the default and reads `ANTHROPIC_API_KEY` / `CLAUDE_MODEL`; `--provider openai` reads `OPENAI_API_KEY` / `OPENAI_MODEL` and calls Chat Completions directly. Historical `gpt-4o-mini` development results are separate from Claude acceptance. Keep keys in environment variables or ignored local files.

## Verify the stack

With Rover Lab running on its default ports:

```powershell
# Both dashboards, camera sizes, three layouts, replay, wrong object, and recovery.
python -B rover_lab/verify.py

# Local HTTP commands, delivery, action limits, and rejected actions; providers blocked.
python -B -m rover_lab.verify_dual_modes --engine-port 18836 --legacy-port 8112 --output runs/dual-modes-check
```

These verifiers reset the test engines; run them while the dashboard is idle. For a port offset, set `ROVER_LAB_URL` / `ROVER_LAB_RUN_DIR` for the dashboard verifier and add that offset to both ports for the local-command verifier. See [Rover Lab verification notes](rover_lab/README.md).

The full offline preflight also runs Python regressions, Node preview and real FFmpeg packaging tests, physical stall/backoff checks, HTTP fetch/reset, timing measurements, scripted agent execution, and native capture:

```powershell
pwsh -File integration/offline_preflight.ps1 -WebotsExe '<existing Webots executable>' -FfmpegBin '<directory containing ffmpeg.exe and ffprobe.exe>'
```

The [local verification record](docs/LOCAL_VERIFICATION.md) identifies the tested revision, commands, observed results, and screenshot provenance. Offline/scripted success verifies those paths; live Claude acceptance, broader command reliability, organizer sign-off, and official recording timing remain separate requirements. A terminal `Done` alone is not a successful delivery verdict.

## Runs and recordings

Generated evidence lives under ignored `runs/` directories. Agent runs have `steps.jsonl` and numbered decision PNGs; private results and native POV captures are stored separately. The model camera is **640 × 480**; dashboard display and native POV feeds are **1280 × 960** on these scenes.

Use the [recording guide](recording/README.md) to export and validate MP4s and the [submission runbook](recording/SUBMISSION.md) for packaging. Official clips require complete rover POV, at least 720p, 10–20 seconds, and the exact command for the first two seconds. Timing-adjusted clips remain rehearsals until playback speed and inference-pause treatment are approved.

## Project ownership

| Owner | Paths and responsibility |
| --- | --- |
| Paras (@parasmani-dev) | `simulation/`, `integration/`, root configuration, `docs/`, and phased integration |
| Vernit (@guptavernit2-afk) | `engine/`: HTTP API, state machine, recovery, and private evaluation |
| Archit (@karchit1128) | `agent/`: both model providers, decision loop, navigation, and request audits |
| Ayush (@ayushyadav0707) | `ui/` and `recording/`: operator interface, export, validation, and packaging |

Follow [AGENTS.md](AGENTS.md) and [integration issue #5](https://github.com/parasmani-dev/hackoween/issues/5) for coordination. Component details: [simulator](simulation/README.md), [agent](agent/README.md), [UI](ui/README.md), and [offline readiness](docs/OFFLINE_READINESS.md).

## Attribution

The Embodify foundation is pinned at `6be154471801f4cea47f3df1f46b000476b3eeb6` in `upstream/embodify`. Its Git history, Apache-2.0 license, NOTICE, and third-party notices are retained. The rover uses its own action interface rather than the upstream arm-oriented API. Geist fonts retain their [SIL Open Font License](rover_lab/site/LICENSE.txt).
