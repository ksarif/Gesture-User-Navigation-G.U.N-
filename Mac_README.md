# G.U.N on macOS

This is the macOS port of Gesture User Navigation (G.U.N), with the dataset and results from our evaluation runs. The Windows version is in the zip in this repository, see `Windows_README.md`.

The port only replaces the Windows cursor, keyboard and camera calls with macOS equivalents (Quartz events in place of SendInput). The pipeline, features, models and evaluation code are the same.

## What we added

| Path | What it is |
|---|---|
| `mac/` | macOS port of `gesture_mouse.py` with double click launchers |
| `dataset/` | The 5 recorded sessions (`session_*.npz`) and labelled camera snapshots (`samples/`) |
| `results/` | `evaluation_report.txt`, `training_report.txt` and the result charts |

## Run on macOS

Needs Python 3.9 to 3.12 with tkinter, or conda. Open the `mac` folder and double click:

1. `1 Record - normal light.command`
2. `2 Record - dim light.command`
3. `3 Record - window behind.command`
4. `4 Evaluate.command`
5. `5 Use as mouse.command` to use it with the last setup

If the launchers do not open after downloading from GitHub, run `chmod +x mac/*.command mac/_run.sh` once in Terminal. Allow Terminal under System Settings, Privacy and Security, for both Camera and Accessibility.

## Keys

W and S sensitivity, A and D dead zone, Q and E thumb press level, Shift start or stop, R recenter, Ctrl recalibrate aim, Space train thumb, Esc cancel (hold 2 seconds to quit).

## Results

Five sessions, one user, MacBook built in camera at 640 by 480 and 30 fps, 1512 by 982 screen, about 58 cm from the camera.

| Condition | Sessions | Click F1, ours | Click F1, distance rule | False clicks per min | Aim error px, ours | Aim error px, tip only | Targets hit |
|---|---|---|---|---|---|---|---|
| Normal room light | 2 | 48.3% | 54.8% | 15.2 | 153 | 211 | 60% |
| Dim light | 2 | 97.0% | 72.8% | 0.0 | 175 | 241 | 93% |
| Window behind | 1 | 95.5% | 95.5% | 0.0 | 128 | 203 | 87% |

The normal room light row includes one failed session where the trained detector came out inverted (F1 0.0%, 3 of 15 targets). The other normal light session alone gave F1 96.6% against 44.2% for the distance rule and 15 of 15 targets. The One Euro filter barely changed hold still shake at the tuned settings. Full numbers are in `results/evaluation_report.txt`.

## Limitations

Needs good light and the whole hand in view. All data is from one user. Left click and drag only. Long use tires the arm.

## AI use

The macOS port was made with Claude. The full AI use disclosure is in our project report.
