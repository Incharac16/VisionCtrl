# VisionCtrl

VisionCtrl is a real-time, webcam-based human-computer interaction project. It
uses MediaPipe hand and face landmarks to drive pointer movement, selected
desktop actions, calibrated pinch-based volume control, and head-tilt desktop
switching. Static and dynamic hand gestures can be classified with PyTorch
models; a geometric classifier provides a fallback for static gestures.

> **Safety:** Live mode sends mouse, keyboard, and volume commands to the
> operating system. Start with `--dry-run` to exercise the pipeline without
> sending those commands.

## Overview

Many desktop interactions require touching a mouse or keyboard. VisionCtrl
explores a camera-only alternative: interpret a user's hand and head movement
as input, then translate a small set of detected gestures into computer
actions. The project combines landmark tracking, gesture recognition,
calibration, temporal filtering, OS input, and a visual status overlay in a
single local application.

## Features

- Tracks one hand and a face from a webcam using MediaPipe Tasks.
- Moves the pointer from the index-finger position, with an active camera
  region, One Euro smoothing, and distance-dependent sensitivity.
- Classifies static gestures with a trained MLP when its checkpoint is
  available, otherwise uses geometric rules. Dynamic gesture inference uses a
  trained GRU over a sliding window of hand features.
- Requires stable, sufficiently confident classifications before dispatching
  discrete gesture actions.
- Supports continuous pinch-to-adjust volume after a two-second hold, with
  user calibration for the minimum and maximum pinch distances.
- Supports calibrated head-tilt desktop switching after a two-second dwell.
- Provides a camera HUD with hand/face status, classification confidence,
  distance, current action, and calibration/volume telemetry.
- Includes tools to collect gesture samples, prepare static features from a
  locally available HaGRID dataset, calibrate face-distance estimation, and
  download MediaPipe model bundles.
- Includes a `--dry-run` mode for exercising the application without sending
  OS input commands.

The configured gesture vocabulary is broader than the actions currently
dispatched by the application. The live action loop currently maps a stable
`point` to pointer movement; `fist` to click; `open_palm` to open the selected
item; `thumbs_down` to close the current window; `swipe_left`/`swipe_right` to
navigation back/forward; and a held `finger_cross` to quit the current
application. It also supports pinch-based volume control, a pinch-based
drag-select interaction, and head-tilt desktop switching. Other labels in the
configured static/dynamic vocabularies do not necessarily have a live action
mapping.

## Architecture and workflow

```text
Webcam frames
    |
    +--> MediaPipe HandLandmarker --> 21 hand landmarks --> normalized features
    |                                                    |--> static classifier
    |                                                    |--> dynamic GRU
    |                                                    +--> pinch/drag state
    |
    +--> MediaPipe FaceLandmarker --> face landmarks --> distance estimate
                                                         +--> head-tilt state

Gesture/state validation --> OS action executors
Webcam frame + detections + state -----------------------> OpenCV HUD
```

`main.py` coordinates the live loop: it reads and mirrors camera frames,
updates the hand and face trackers, extracts features, runs available
classifiers, updates state machines, sends permitted actions, and draws the
HUD. Face detection is sampled less often than hand detection to limit
processing overhead. The static gesture validator uses confidence, consecutive
stable frames, and a cooldown to reduce accidental repeated actions. Dynamic
classification uses a 30-frame feature sequence and a motion pre-filter.

Face distance is estimated with the pinhole-camera relationship
`distance = focal_length * known_face_width / observed_face_width`. The
default focal length is a rough starting point; use the calibration utility
for a particular camera. Head-tilt and volume calibrations are saved locally
under `models/` when completed.

## Project structure

```text
visionctrl/
├── main.py                       # Live camera loop and system orchestration
├── src/
│   ├── actions.py                # Mouse, keyboard, media, and volume actions
│   ├── config.py                 # Gesture labels and tunable configuration
│   ├── dynamic_gesture.py        # Sliding-window dynamic gesture inference
│   ├── face_distance.py          # Face landmarks, distance, and head pose
│   ├── features.py               # Hand landmark normalization and features
│   ├── filters.py                # One Euro filtering
│   ├── gesture_classifier.py     # Static MLP with rule-based fallback
│   ├── gesture_validation.py     # Stability, confidence, and cooldown logic
│   ├── hand_tracker.py           # MediaPipe hand landmark tracking
│   ├── head_yaw_gesture.py       # Head-tilt calibration and dwell logic
│   ├── models.py                 # Static MLP and dynamic GRU definitions
│   ├── overlay.py                # OpenCV HUD and landmark drawings
│   ├── pointer_control.py        # Hand-to-pointer mapping and smoothing
│   ├── rule_classifier.py        # Geometric static gesture fallback
│   └── volume_control.py         # Pinch volume calibration and state machine
├── tools/
│   ├── calibrate_distance.py     # Camera-specific distance calibration
│   ├── collect_dynamic_data.py   # Dynamic gesture sequence collection
│   ├── collect_static_data.py    # Static gesture feature collection
│   ├── download_models.py        # MediaPipe .task model downloader
│   └── prepare_hagrid.py         # HaGRID images to landmark features
├── tests/                        # Camera-free unit tests
├── data/
│   ├── static/                   # Locally collected (ignored) .npy features
│   └── dynamic/                  # Locally collected (ignored) .npy sequences
├── models/
│   ├── hand_landmarker.task      # MediaPipe hand model bundle
│   ├── face_landmarker.task      # MediaPipe face model bundle
│   ├── static_gesture_mlp.pt     # Static gesture checkpoint
│   └── dynamic_gesture_gru.pt    # Dynamic gesture checkpoint
├── requirements.txt              # Python dependencies
├── train_static_gesture.py       # Static MLP training program
├── train_dynamic_gesture.py      # Dynamic GRU training program
├── run.sh                        # POSIX setup and application launcher
├── train.sh                      # Static model training launcher
└── train_dynamic.sh              # Dynamic model training launcher
```

Training samples (`data/**/*.npy`) and generated personal calibration files
(`models/*calibration.json`) are excluded from Git by default. The calibration
files can be recreated in the application; training samples can be collected
again with the included tools. Model checkpoints and MediaPipe task bundles
are kept separately from those generated per-user files.

## Requirements

- Python 3.9 or newer (use a Python version supported by the installed
  MediaPipe and PyTorch releases).
- A webcam and a desktop session for live interaction.
- The dependencies listed in [`requirements.txt`](requirements.txt):
  OpenCV, MediaPipe, NumPy, PyTorch, PyAutoGUI, and pytest.
- On Windows, `pycaw` and `comtypes` are installed as optional,
  platform-specific volume-control dependencies. Without a working Windows
  audio backend, volume control falls back to media-key presses.
- The included `.task` MediaPipe model bundles, or network access once to
  download missing bundles with `tools/download_models.py`.

## Installation and setup

Clone the repository and enter its directory:

```bash
git clone https://github.com/Incharac16/VisionCtrl.git
cd VisionCtrl
```

### macOS and Linux

`run.sh` creates a local `.venv` if needed, installs the requirements when
necessary, downloads missing MediaPipe task bundles, and starts the app:

```bash
bash run.sh --dry-run
```

Once the camera feed and HUD are working, run live mode with:

```bash
bash run.sh
```

### Windows

Use PowerShell to create an environment, install dependencies, and fetch any
missing model bundles:

```powershell
py -m venv .venv
.\.venv\Scripts\Activate.ps1
python -m pip install --upgrade pip
python -m pip install -r requirements.txt
python tools\download_models.py
```

Launch in dry-run mode first, then omit `--dry-run` to enable OS actions:

```powershell
python main.py --dry-run
python main.py
```

The shell launcher scripts target POSIX environments; use the direct Python
commands above in Windows PowerShell.

Allow camera access for the terminal/application when prompted. Actual
desktop-switching shortcuts and OS-level actions depend on the operating
system and desktop environment.

## Running the application

```bash
python main.py --dry-run                 # Process frames, do not send OS actions
python main.py --debug                   # Show additional landmark/volume detail
python main.py --no-window               # Run without the OpenCV display window
python main.py --camera-index 0          # Select a camera device index
```

The application also accepts these options when launched through `run.sh`,
for example `bash run.sh --debug`. Press `q` in the OpenCV window to quit,
`c` to calibrate head tilt (followed by volume calibration), and `v` to run
volume calibration directly. Calibration keys require the window and are not
available in `--no-window` mode.

## Training and data tools

The static and dynamic classifiers use feature arrays rather than raw camera
images. Training is optional for running the rest of the application: static
gestures fall back to the geometric classifier if the static checkpoint is
unavailable; dynamic inference requires a trained dynamic checkpoint.

Collect static gesture features (`SPACE` captures, `q` quits), then train the
MLP:

```bash
python tools/collect_static_data.py --label pinch --out data/static
python train_static_gesture.py --data-dir data/static --epochs 60
```

Collect dynamic gesture sequences (`r` starts a 30-frame capture, `q` quits),
then train the GRU:

```bash
python tools/collect_dynamic_data.py --label swipe_left --out data/dynamic
python train_dynamic_gesture.py --data-dir data/dynamic --epochs 60
```

The training programs save their best validation checkpoint under `models/`
by default. For static training from HaGRID, first prepare a local dataset and
then run the static training program:

```bash
python tools/prepare_hagrid.py --hagrid-dir PATH_TO_HAGRID --out data/static --max-per-class 500
python train_static_gesture.py --data-dir data/static --epochs 60
```

Do not commit a downloaded dataset unless you have verified its license and
have permission to redistribute it.

For a camera-specific face-distance estimate, stand at a measured distance
and capture samples:

```bash
python tools/calibrate_distance.py --known-distance-cm 60
```

The utility prints a focal-length value to copy into
`DistanceConfig.focal_length_px` in `src/config.py`.

## Important modules and scripts

| File | Purpose |
| --- | --- |
| `main.py` | Camera setup, real-time orchestration, state updates, OS action dispatch, and HUD. |
| `src/config.py` | Gesture vocabularies, camera defaults, and tunable thresholds. |
| `src/features.py` | Converts 21 hand landmarks into normalized coordinates and a 53-value feature vector. |
| `src/gesture_classifier.py` / `src/rule_classifier.py` | Static MLP inference and geometric fallback. |
| `src/dynamic_gesture.py` / `src/models.py` | Dynamic sequence buffering and PyTorch MLP/GRU model definitions. |
| `src/gesture_validation.py` | Confidence threshold, stability requirement, and action cooldown. |
| `src/face_distance.py` / `src/head_yaw_gesture.py` | Face-distance estimate and calibrated head-tilt dwell actions. |
| `src/volume_control.py` | Pinch hold, distance-to-volume mapping, and calibration flow. |
| `src/pointer_control.py` / `src/filters.py` | Camera-to-screen pointer mapping and smoothing. |
| `src/actions.py` | Platform-specific mouse, keyboard, media, desktop, and volume commands. |
| `src/overlay.py` | OpenCV status HUD and landmark/calibration visualizations. |
| `tools/download_models.py` | Downloads the MediaPipe task bundles if they are absent. |
| `tools/collect_static_data.py` / `tools/collect_dynamic_data.py` | Creates labeled landmark-feature training arrays. |
| `train_static_gesture.py` / `train_dynamic_gesture.py` | Trains the static MLP and dynamic GRU checkpoints. |

## Tests

Run the camera-free unit tests with:

```bash
python -m pytest tests/ -v
```

The tests cover feature geometry, rule-based classification, filtering,
gesture validation, volume behavior, calibration validation, and dry-run
actions. They do not require a webcam.

## Screenshots

No screenshots are currently included in the project.

## Limitations and future work

VisionCtrl currently expects a visible hand and face and can be affected by
lighting, occlusion, camera placement, and per-user gesture variation.
Distance estimates depend on camera calibration and an approximate face
width. The live action loop dispatches only a subset of the configured
gesture labels. Further work could expand validated gesture-to-action
mappings, improve training-data coverage across users and environments, and
add tested platform-specific setup and interaction guidance.

## Contributing

Contributions are welcome. Please open an issue to discuss larger changes,
and include relevant tests with behavior changes. Run the test command above
before submitting a pull request.

## Author

Maintained by the VisionCtrl repository owner, [Incharac16](https://github.com/Incharac16).

## License

No license file is currently included. All rights are reserved unless and
until a license is added; please contact the repository owner before
redistributing or reusing this project.
