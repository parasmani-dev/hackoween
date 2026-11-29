# Local Rover Lab verification

Verified on **November 29, 2026**, using main `af017103e99f0965a416990aeff7321d47e92e21` plus launcher fix `a715851`. Environment: Windows, Webots R2025a, Python 3.14.0, Pillow 12.3.0, PowerShell 7.6.9, Node.js 25.2.1, and the installed FFmpeg/ffprobe tools. All work used an isolated `codex/rover-readme-screenshots` checkout; existing working changes were preserved.

## Local startup

From the integrated checkout, using the existing portable Webots installation:

```powershell
pwsh -NoProfile -File rover_lab/start.ps1 -WebotsExe '<existing Webots executable>'
```

The site runs at `http://127.0.0.1:8113/`; Scenario 1 uses engine port 18836 and UI port 8112, and Scenario 2 uses engine port 18846. The launcher prints process IDs. Runtime evidence is in `runs/rover-lab-8113/`.

## Offline preflight

```powershell
pwsh -NoProfile -File integration/offline_preflight.ps1 -WebotsExe '<existing Webots executable>' -FfmpegBin '<existing FFmpeg bin directory>'
```

**Passed:** 111 Python regressions, Node preview health, real FFmpeg/ffprobe submission packaging, physical forward/reverse no-contact stalls at 2.016 simulation seconds, 0.100 m collision backoff, recovery, HTTP/UI lifecycle, two consecutive reset fetches, private verdict isolation, motion timing, and native POV capture. The real agent runner completed 11 scripted decisions with private verdict `pass` and zero model calls. UI/server JavaScript syntax checks also passed.

Idle/read, pickup, and drop advanced zero simulation time. The 0.5 m drive measured 0.49934 m; the 90-degree turn measured 88.88 degrees in 1.056 simulation seconds. Capture-inclusive wall cadence varied with concurrent load and is not a scene-FPS or universal performance guarantee.

Local transcript: `runs/offline-preflight-5f3d4a916cf7482e87edb27c87087586.log`.

## Dashboard, cameras, evaluation, and replay

```powershell
python -B rover_lab/verify.py
```

| Check | Observed result |
| --- | --- |
| Scenario 1 scripted red-sphere delivery | Pass |
| Agent camera | JPEG, 640 × 480 |
| Both scenarios' front/spectator display feeds | JPEG, 1280 × 960 |
| Invalid layout arrays/objects | HTTP 400 |
| Layout change during an active run | HTTP 409 |
| Layout A | Pass, 17 decisions, 0 contacts |
| Layout B | Pass, 15 decisions, 0 contacts |
| Layout C | Pass, 11 decisions, 0 contacts |
| Deliberately wrong object | Correctly scored `fail_wrong_object`, 15 decisions |
| Deliberate collision and recovery | Pass, 21 decisions, 1 deliberate collision; recovery precedes delivery |
| Replay | Journals, decision counts, and before/after 640 × 480 PNGs verified |

An initial main-branch run failed the collision rehearsal: the newly enabled optional depth guard rejected the deliberately unsafe contact move, and the fixed script continued from the wrong pose. Fix `a715851` keeps depth enabled for Scenario 1 and unavailable for Scenario 2's operator-only scripted fixture. Agent safety guards, both providers, physical collision handling, and the shared contract are unchanged. A fresh launch passed the entire verifier. The initial failure remains in `runs/dashboard-verification.log`; the passing rerun is in `runs/dashboard-verification-fixed.log`, with `runs/rover-lab-8113/offline-report.json`.

## Local command flow

```powershell
python -B -m rover_lab.verify_dual_modes --engine-port 18836 --legacy-port 8112 --output runs/readme-dual-modes
```

Both provider transports were blocked and both provider keys were empty for this verifier.

| Command/check | Observed result |
| --- | --- |
| `bring the red ball to the green zone` | Pass, 33 actions, 0 contacts |
| `move forward 50 cm, turn left 90 degrees` | Completed, 4 actions |
| `move forward 50 cm`, cap 1 | Stopped at the configured limit after 1 action |
| `drop` while empty | Rejected, 1 decision, no unsafe mutation |
| Missing authentication | HTTP 403 |
| Unsupported commands / unavailable live mode | HTTP 400 before Start |

All four runs finalized native capture. Provider calls and tokens were zero. Local report: `runs/readme-dual-modes/report.json`; transcript: `runs/dual-modes-verification.log`.

In the browser, `fetch the red sphere` asked for a destination zone while the engine stayed Idle. After entering the complete command, **Start local run** delivered the sphere: `attempt-s0g4rmwx` / `run-l1ua0zd2`, pickup at action 14, in-zone drop at action 33, no contacts or rejected proposals, zero API calls/tokens, and 285 complete native 1280 × 960 POV frames. Both displayed images loaded at 1280 × 960; no browser console errors were recorded for this run.

## Screenshots

These are actual browser JPEG captures from the local application. Crops select existing page regions; no results, images, or labels were replaced. Full-page captures are retained where indicated. They show operator evidence, never images sent to a model.

| File | Contents |
| --- | --- |
| [rover-dashboard-result.jpg](screenshots/rover-dashboard-result.jpg) | Requested composition: command, successful result, recent five actions, and rover camera from the 33-action local delivery |
| [rover-dashboard-full.jpg](screenshots/rover-dashboard-full.jpg) | Complete Scenario 1 page, including controls and spectator view |
| [rover-jury-results.jpg](screenshots/rover-jury-results.jpg) | Scenario 2 dashboard, completed delivery, camera feeds, replay, and three-layout results |
| [rover-decision-replay.jpg](screenshots/rover-decision-replay.jpg) | Selected turn, exact action payload/result, and before/after camera frames |

## Scope of the result

The checked offline/local flows pass after the launcher fix. No paid provider call or official hidden slot was used. This does not establish current live Claude/OpenAI autonomy, unrestricted command understanding, final-machine render FPS, hosted deployment behavior, or organizer acceptance. Official playback-clock/inference-pause approval and three-command Claude acceptance remain separately tracked in [issue #5](https://github.com/parasmani-dev/hackoween/issues/5).
