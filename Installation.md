# Installation

ANDrate is a toolbox for collecting event boundaries, continuous ratings, and optional webcam-based gaze coordinates through a local browser interface.

## Requirements

Use a writable folder, Python 3.10 or newer, and a modern desktop browser. Python 3.12 is the development test target; other Python versions require verification. A webcam and camera permission are needed only when eye tracking is enabled. Internet access is needed for the first dependency installation and may be needed for missing gaze model resources. Browser media decoding depends on codecs as well as file extensions.

## Quick installation

1. Download and extract the source package. Keep its folders together.
2. Install Python from https://www.python.org/downloads/ if necessary. On Windows enable the Python PATH option or install the Python launcher.
3. On macOS double-click `Start_ANDrate.command`; on Windows double-click `Start_ANDrate.bat`. Alternatively, open a terminal in the extracted directory and run `python3 setup_and_run.py` (Windows: `py -3 setup_and_run.py`).
4. The script creates `.venv`, installs the two backend dependencies, and opens http://127.0.0.1:9005. Keep the terminal open during a session.

If macOS does not permit double-click execution, use the terminal command above. Do not change system security settings to run an unfamiliar package.

## Manual installation

macOS/Linux:

```sh
python3 -m venv .venv
.venv/bin/python -m pip install -r requirements.txt
.venv/bin/python launch.py
```

Windows Command Prompt:

```bat
py -3 -m venv .venv
.venv\Scripts\python -m pip install -r requirements.txt
.venv\Scripts\python launch.py
```

The backend requires Flask and requests. Eye tracking runs in browser JavaScript; the Python MediaPipe and OpenCV packages from the original dependency list are not imported by this backend. `requirements-original.txt` preserves the previous list.

## Ports and storage

Use `python3 setup_and_run.py --port 9006` if 9005 is busy. `--no-browser` starts without opening a tab. Visit the displayed local URL manually. The launcher binds to this computer only; it is not a public experiment hosting setup.

Source runs store media in `uploads/` and CSVs in `data/`. A packaged executable defaults to `~/ANDrate/` (the user's home directory). The `ANDRATE_HOME` environment variable can override that location. Browser configuration is separate: it is saved in localStorage for the current browser and URL origin, including the port.

See [Quick start](Quick-Start) and [Troubleshooting](Troubleshooting).
