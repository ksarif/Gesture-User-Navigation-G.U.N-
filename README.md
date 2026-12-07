Finger Gun Mouse (Group 6, SEA710)
Control the Windows cursor with a webcam. Point your index finger like a finger gun to aim, and fold your thumb down to left click. Your real mouse keeps working.

Install
1.	Install Python 3.12 (64 bit) for Windows.
2.	Put all files in one folder, for example C:\Users\shado\Desktop\Gesture User Navigation.
3.	Double click setup.bat once. It makes the gesture_env environment and installs mediapipe, opencv-python and numpy from requirements.txt.
4.	Double click run.bat. The first run opens the full screen setup. The hand model hand_landmarker.task downloads by itself if it is missing.
Options
Run from a terminal in the folder, for example run.bat --setup --condition "dim light".

Option	What it does
--setup	Run the full setup again
--condition "dim light"	Label this setup session in the dataset (default normal)
--evaluate	Evaluate every saved session in dataset and exit (same as evaluate.bat)
--camera N	Use camera number N
--no-log	Do not write troubleshooting\diagnostics.csv
--no-preview	Hide the camera window outside setup

Keys
W and S sensitivity, A and D dead zone, Q and E thumb press level, Shift start and stop, R recenter, Ctrl recalibrate aim, Space train thumb, Esc cancel (hold 2 seconds to quit).

Dependencies: Python 3.12, mediapipe, opencv-python, numpy. Windows only (uses the Windows SendInput function).
