# Set up Touchline

Start with the invented-data replay. It runs without a challenge download,
prediction CSV, GPU or training environment. Windows with Python 3.13 is the
recorded test platform; native macOS/Linux execution is not newly verified.

## New checkout

Install Git and Python 3.13, then open PowerShell:

```powershell
git clone --config core.autocrlf=false https://github.com/kkamali04/Touchline-ViscaElBarca.git
cd Touchline-ViscaElBarca
.\setup-git.ps1
py -3.13 -m venv .venv
.\.venv\Scripts\python.exe -m pip install -r requirements-lock.txt
.\replay.ps1 -Demo
```

Open <http://127.0.0.1:8771/>, wait for preparation, and press **Play**. The
**Invented tracking** badge and **No CSV overlay** distinguish the generated
demo from a supplied match. Seek along the timeline to inspect another frame.
Keep the terminal open. Stop with **Ctrl+C**, or run `.\stop-replay.ps1` in a
second PowerShell window from the checkout.

`setup-git.ps1` enables the tracked size hooks, local privacy exclusions,
fast-forward-only pulls and exact-byte checkout settings. Run it before placing
data or environments in a clone. Never bypass the hooks.

If `py -3.13` is missing, use an installed Python 3.13 executable:

```powershell
& 'C:\path\to\Python313\python.exe' -m venv .venv
```

On macOS/Linux, create a Python 3.13 venv, install the same lockfile, and launch
with `.venv/bin/python -m replay_v2 --demo --open`. PowerShell launchers use
Windows environment paths. For a non-PowerShell clone, configure Git locally:

```sh
git config core.hooksPath .githooks
git config core.excludesFile "$PWD/.gitignore.team"
git config core.autocrlf false
git config pull.ff only
git config pull.rebase false
```

## Existing checkout after the rename

The repository is now **Touchline-ViscaElBarca**. Existing local folder names do
not need to change. Run from your own clone, preserving any local edits:

```powershell
git status --short
git remote set-url origin https://github.com/kkamali04/Touchline-ViscaElBarca.git
git pull --ff-only
.\setup-git.ps1
```

If the pull reports divergence or local changes, stop and inspect them; do not
reset or merge automatically. GitHub redirects the old repository URL, but new
clones and documentation use the new name. Historical checkpoints keep their
original names and dates.

## Use your authorized match data

The full replay and inference workflow expects this layout:

```text
your-data-root/
  tactical/
    BAR-ATH_tactical_atd.xml
    BAR-ATH_tactical_atd.txt
```

Obtain these through the organizer's authorized participant process described
in [DATA.md](../more-than-a-hack-2027-main/DATA.md#getting-it). The public source
code does not grant access to licensed match assets. The original download may
no longer be available; the invented-data demo remains usable without it.

```powershell
$DataRoot = 'C:\path\to\challenge\data'
.\start-match.ps1 -DataDir $DataRoot
```

This runs the frozen estimator from ATD inputs, validates the generated CSV,
writes unique local CSV/report outputs under `local/match-runs/`, then starts
the replay with those predictions. It does not infer from a precomputed answer
CSV. Use `-Port 8772` for another port or `-NoBrowser` to suppress browser opening.

Inference alone, with explicit local destinations:

```powershell
.\run-candidate.ps1 --data-dir $DataRoot --no-cache --out local/manual-run/candidate.csv --report local/manual-run/run.json
```

To replay an existing local prediction CSV without rerunning inference:

```powershell
.\replay.ps1 -DataDir $DataRoot -Predictions 'C:\path\to\candidate.csv'
```

Keep inputs, timelines, caches, model-training downloads and environments out of
Git. Never use the challenge ground truth or hand-corrected match labels for
training/tuning. The official output contract is 199,319 ordered `frame,label`
rows; [the requirements guide](REQUIREMENTS_AND_READINESS.md) gives the details.

## Compare with a local video

In the viewer, choose your local **tactical MP4**, check **Link controls — same
tactical timeline**, and use offset **0** for the original full tactical recording.
The video stays in your browser. Broadcast edits and highlights have a different
clock and cannot be assumed to align. A Drive share link opens an independent
preview; its controls are not synchronized. [Video guide →](VIDEO_COMPARISON.md)

## Troubleshooting

| Symptom | Action |
|---|---|
| Python environment missing | Create `.venv` with Python 3.13, then install `requirements-lock.txt`. |
| Port already in use | Launch `.\replay.ps1 -Demo -Port 8772`, then open the printed address. |
| Old page has fixed dots or a 404 | Open the newly printed address in a fresh tab; use `replay_v2`, not a saved static HTML file. |
| Missing ATD inputs | Point `-DataDir` at the root containing `tactical/`; try `-Demo` if assets are unavailable. |
| Players disappear or jump | Missing observations and anonymous slot changes are source limitations; display interpolation does not restore identities. |

[Replay commands and storage](../REPLAY.md) · [Viewer guide](VIEWER_GUIDE.md) ·
[Agent guide](AGENT_GUIDE.md) · [Project map](PROJECT_MAP.md)
