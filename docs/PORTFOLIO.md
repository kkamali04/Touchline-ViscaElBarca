# Touchline · technical overview

**Team ViscaElBarca · More Than A Hack 2027**

Touchline explores how to turn noisy football tracking into a useful possession
timeline and a replay that a person can inspect. The initial challenge asked for
one possession label per tactical frame, including dead play and periods with
no answer. Its organizers supplied tracking; building a detector was optional.

## Two related workflows

| Workflow | Input and output | What this checkout includes |
|---|---|---|
| **Hackathon possession + replay** | Supplied tactical ATD XML/TXT → H/A/D/X timeline and coordinate replay; optional local tactical video. | Frozen `noise-v2` estimator, numeric model, official validator, `replay_v2`, setup and selected aggregate evidence. |
| **Later broadcast-vision prototype** | Public broadcast highlights → estimated player-body pose overlays and partial top-down mapping. | Context only. The separate experimental pipeline, pretrained pose weights, footage and edited showcase MP4 are not packaged here. |

The video prototype explored pretrained detections, optical flow, crop-based
YOLO26n-pose, camera-to-pitch homography, confidence filtering and cached vision
observations. Its selected highlights are not evidence of full-match detection,
stable identities, calibrated speed, possession-from-video accuracy or complete
22-player reconstruction. Do not describe this checkout as an installable video
detector based on that film.

## Included architecture

1. **Parse tracking.** Read ATD metadata and ordered coordinate records while
   preserving anonymous team slots, missing observations and input hashes.
2. **Compute features.** Combine player-ball proximity, observation counts and
   collective motion with a local-linear ball-motion transform. Missing data
   remains unknown rather than becoming an invented position.
3. **Estimate a sequence.** Evaluate a frozen numeric tree ensemble, then decode
   an H/A/D sequence with temporal transition costs. Apply the declared graded
   periods and documented selected-config override; use X outside the graded span.
4. **Write and validate.** Atomically write ordered `frame,label` output and run
   the organizer's format check. Keep aggregate resource/provenance reports.
5. **Review the result.** Cache coordinates for a local browser replay, attach an
   optional prediction overlay, and link a local tactical video to its clock.

The [project map](PROJECT_MAP.md) traces exact entry points. The [method](../SOLUTION.md)
describes model training, selection, external holdout results and limitations.

## Engineering choices

- **CPU inference:** NumPy plus small numeric JSON trees avoids shipping a
  training framework or executable pickle model in the inference path.
- **Sequence reasoning:** temporal decoding favors coherent spells rather than
  deciding possession independently from the nearest player at every frame.
- **Bounded storage:** streaming parsing and bounded motion windows reduce
  intermediate player storage. Whole-process peak memory is measured separately
  from retained array size.
- **Inspectable replay:** browser-side interpolation, exact-sample mode, explicit
  missingness and separate video controls help reveal input and alignment issues.
- **Reproducibility:** frozen source/model fingerprints, dependency locks,
  deterministic output checks and package manifests identify tested versions.

## Evidence you can explain

The recorded November 17 Windows release generated the full 199,319-row CSV in
roughly 51–53 seconds, with roughly 114 MiB peak inference-worker working set.
Those measurements exclude browser memory; replay-cache preparation is separate.
They are historical measurements, not a benchmark rerun for this README update.
See the [video-comparison release checkpoint](../PROJECT_STATE.md) for the
52-second runs and their worker-memory measurements.

The project retains independent blind synthetic checks, fresh-package
input-to-CSV acceptance, deterministic repeat output and official format
validation. External Sportec/DFL results are reported separately from the hidden
challenge. [Acceptance](../reports/overnight-acceptance.json) ·
[full results and provenance](../SOLUTION.md)

**Limits:** hidden-match accuracy/ranking and official submission acceptance are
not established here. The selected config contains a disclosed match-specific
pre-second-kickoff dead-play override. A teammate's
[safety branch](https://github.com/kkamali04/Touchline-ViscaElBarca/tree/safety/remove-match-specific-dead-label-20261117)
removes that behavior but needs its own acceptance before promotion. The later
pose/mapping prototype has no measured joint or pitch-calibration accuracy.

## Describing the project

**One line:** Touchline is a CPU-based football possession pipeline with an
interactive tactical replay, built by team ViscaElBarca for More Than A Hack 2027.

Possible team-project resume bullets, subject to your actual contribution:

- Built a Python/NumPy pipeline that converts noisy football tracking into a
  validated 199,319-frame possession timeline using a numeric tree ensemble and
  temporal decoding.
- Developed a local tactical replay with seeking, explicit missing-data handling
  and synchronized optional video comparison; supported reproducibility through
  frozen model/source fingerprints and independent acceptance testing.

Only claim the parts you personally contributed. Use the later computer vision
prototype as a separate discussion/demo, with its source and validation scope
made clear. Do not claim a competition placement, challenge accuracy score or
end-to-end video detection feature that this repository does not establish.

[Try the demo](SETUP.md) · [Source and dataset credits](../THIRD_PARTY.md) ·
[Research history](../research/README.md)
