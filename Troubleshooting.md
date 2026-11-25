# Troubleshooting

- **Python not found:** install Python, reopen the terminal, and check `python3 --version` (Windows: `py -3 --version`).
- **Dependency installation fails:** check internet/proxy settings and writable disk space. Run the manual installation commands to see the error. Do not use sudo pip. If an environment was moved between computers, delete only `.venv` and rerun setup; keep `data/` and `uploads/`.
- **Address already in use:** close the previous ANDrate service, or use `--port 9006`. Re-enter configuration when using a different port.
- **Browser page does not open:** keep the server terminal open and visit the URL it prints. Use the launcher rather than opening HTML files directly.
- **Media is listed but will not play:** the browser may not support its codec. Test a browser-compatible encoding.
- **No camera or no gaze:** enable eye tracking, grant browser and operating-system camera access, close competing camera applications, improve lighting, and repeat calibration. Inspect browser errors for model-resource failures. A display toggle does not control recording.
- **Configuration disappeared:** use the same browser profile, URL, and port. Site-data clearing removes local settings.
- **CSV missing:** explicitly export/save before leaving; check both the selected server folder and browser Downloads. Inspect the server terminal for save errors.
- **Analysis finds no files:** check folder selection, expected suffixes, participant naming, axis settings, and CSV headers. Automatic loading is not recursive.
- **Only one analysis export downloads:** permit multiple downloads for the local site.
- **Standalone macOS build blocked:** a local unsigned build is not a signed/notarized public installer. Use the Python source installation if needed.

When reporting a problem, include OS, Python/browser versions, steps, and the error message. 
