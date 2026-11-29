![Touchline — Football possession, made visible. Team ViscaElBarca.](assets/touchline-header.svg)

<p align="center">
  <a href="docs/AGENT_GUIDE.md">Set up with an agent</a> ·
  <a href="docs/SETUP.md">Install yourself</a> ·
  <a href="#see-it-work">See the replay</a> ·
  <a href="docs/PORTFOLIO.md">Technical overview</a> ·
  <a href="SOLUTION.md">Method and results</a>
</p>

Touchline estimates **which football team has possession, and when play stops**.
It turns supplied player and ball tracking into a frame-by-frame possession
timeline, then lets you inspect the movement and predictions in a local tactical
replay. Built by **team ViscaElBarca** for
[More Than A Hack 2027](https://github.com/metrica-sports/more-than-a-hack-2027).

**Try the invented-data demo without downloading a match.** The included
tracking-based estimator runs on CPU; no GPU or model training is needed to use it.

## Why Touchline?

- **Turn noisy tracking into a timeline.** Geometry, motion features, a small
  tree model and temporal decoding estimate possession across a whole match.
- **Inspect the movement behind the labels.** Replay observed player and ball
  coordinates, seek to a frame, and compare the optional possession overlay.
- **Compare with video locally.** Link your own tactical MP4 to the replay clock.
  Missing observations and anonymous track slots stay visible as limitations.
- **Keep runs reproducible.** Frozen numeric model weights, source fingerprints,
  the organizer's format validator and versioned acceptance records accompany
  the code. Inputs and generated match timelines stay on your computer.

## The challenge

The initial hackathon task was to label **199,319 tactical frames** as home
possession, away possession, dead ball or no answer. The organizers supplied
tracking, so video detection was optional. The engineering problem was inferring
coherent possession spells despite gaps, missing ball positions and tracking noise.

This repository packages that estimator and the coordinate replay. Our later
broadcast-video pose showcase is a **separate experimental prototype**;
[the technical overview explains the distinction](docs/PORTFOLIO.md#two-related-workflows).

## See it work

![Touchline coordinate replay with invented tracking and a synthetic test-pattern video](assets/replay-demo.png)

*Actual viewer screenshot using invented coordinates and synthetic video, with
no possession CSV overlay. It demonstrates the interface, not match accuracy.*

- **Mint / peach dots:** anonymous home / away track slots. The white dot is the ball.
- **Motion:** follows supplied observations; gaps and identity changes are not repaired.
- **H / A / D / X:** home possession / away possession / dead ball / no answer.

Use **`replay_v2`** for this replay. The older `review_app` demo is illustrative;
[which page to open →](docs/TOUCHLINE.md).

## Get started

Give your coding agent this prompt:

> Set up https://github.com/kkamali04/Touchline-ViscaElBarca for me. Read
> AGENTS.md, docs/AGENT_GUIDE.md and docs/SETUP.md. Run the invented-data replay,
> verify that players move and seeking works, then give me the local URL and
> stop command. Keep match inputs and prediction CSVs local. Do not train models
> or submit anything to the competition.

### Install yourself

Install **Git** and **Python 3.13**, then run in PowerShell:

```powershell
git clone --config core.autocrlf=false https://github.com/kkamali04/Touchline-ViscaElBarca.git
cd Touchline-ViscaElBarca
.\setup-git.ps1
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\replay.ps1 -Demo
```

Open [localhost:8771](http://127.0.0.1:8771/), wait for preparation, then press
**Play**. Look for **Invented tracking** and **No CSV overlay**. Keep the terminal
running; stop with **Ctrl+C** or `.\stop-replay.ps1` from another shell.

For macOS/Linux, an existing clone, another port, or missing Python launcher,
see [setup and troubleshooting](docs/SETUP.md).

### Use authorized match data

With a data root containing the supplied tactical ATD XML and TXT:

```powershell
$DataRoot = 'C:\path\to\challenge\data'
.\start-match.ps1 -DataDir $DataRoot
```

This runs fresh inference, validates the CSV, saves local outputs and opens the
replay with the predictions attached. Match data is downloaded separately under
the organizer's terms. [Exact input layout and commands →](docs/SETUP.md#use-your-authorized-match-data)

## How it works

```mermaid
flowchart LR
  ATD["Supplied player + ball tracking"] --> F["Geometry + motion features"]
  F --> M["Frozen tree model + temporal decoder"]
  M --> CSV["Frame-by-frame possession CSV"]
  ATD --> R["Local coordinate replay"]
  CSV --> R
  V["Optional local tactical video"] -. "linked playback" .-> R
```

**Python + NumPy** handle inference; **pandas** supports the official validator.
The replay uses a local Python server and browser JavaScript. The selected model
is **noise-v2**, exported as numeric JSON so scikit-learn is needed only for
training. [Architecture and engineering decisions →](docs/PORTFOLIO.md)

## What the evidence shows

| Recorded Windows CPU measurement | Result |
|---|---|
| Full-match, uncached input-to-validated CSV | About **51–53 seconds** |
| Peak inference-worker working set | About **114 MiB** |

These are historical measurements of the identified November 17 release, not
new benchmarks or hardware guarantees. Replay-cache preparation and browser
memory are separate. [Video-comparison release measurements](PROJECT_STATE.md) ·
[earlier acceptance record](reports/overnight-acceptance.json) ·
[method, external validation and reproducibility limits](SOLUTION.md)

**Hidden-match accuracy and competition ranking are unknown.** Format validation
and moving dots establish output/replay behavior, not possession accuracy.
The selected model includes a disclosed match-specific dead-play override;
the [method](SOLUTION.md) and
[teammate safety branch](https://github.com/kkamali04/Touchline-ViscaElBarca/tree/safety/remove-match-specific-dead-label-20261117)
document that limitation. The branch has not been promoted into this release.

## Explore the project

| Goal | Start here |
|---|---|
| Understand the design and project story | [Technical overview](docs/PORTFOLIO.md) · [Project map](docs/PROJECT_MAP.md) |
| Run or troubleshoot the viewer | [Setup](docs/SETUP.md) · [Viewer guide](docs/VIEWER_GUIDE.md) · [Video comparison](docs/VIDEO_COMPARISON.md) |
| Inspect the estimator and evidence | [Solution](SOLUTION.md) · [Research](research/README.md) · [Validation](validation/README.md) |
| Check the original challenge contract | [Requirements](docs/REQUIREMENTS_AND_READINESS.md) · [Technical submission draft](docs/TECHNICAL_SUBMISSION.md) |
| Develop or hand off to an agent | [Agent guide](docs/AGENT_GUIDE.md) · [AGENTS.md](AGENTS.md) · [Repository scope](docs/REPOSITORY_SCOPE.md) |

The full Git checkout includes the replay; the historical 106-member MVP ZIP has
a smaller scope. Keep licensed match assets, CSVs, caches and private review
packs outside Git. [Source and data attribution](THIRD_PARTY.md) ·
[Visual sources](assets/README.md)
