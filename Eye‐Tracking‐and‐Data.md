# Eye tracking and exported data

## Calibration

WebGazer estimates gaze from webcam input in the browser. Calibration uses nine targets with five clicks per target, followed by a five-second central fixation check. The score uses up to the first 50 valid gaze samples and converts mean pixel distance from the center into a bounded 0–100 score, normalized by half the window height.

This score is not visual-angle accuracy and is not the percentage of samples correctly assigned to an area of interest. Window geometry, lighting, head movement, and camera conditions matter. Repeat calibration when prompted; use a consistent setup and review data quality. Some failure messages in the current interface mention 60 even if a different threshold was configured.

## What is saved

The toolbox's gaze CSV exporter saves timestamps, estimated coordinates, region indicators, and a calibration score. It does not export webcam recordings. Camera processing occurs in the browser; model resources may be requested over the network if missing locally. This is a description of this implementation, not a comprehensive privacy audit.

Gaze can inform attention checks. The current toolbox does not establish that a participant is human and has no validated AI-agent detection classifier.

## CSV schemas

Segmentation: `Start,End,Label` (check the actual exported header for the current build); times are milliseconds and rows describe successive intervals.

One-dimensional rating: `ms,<X label>`.

Two-dimensional rating: `ms,<X label>,<Y label>`.

Gaze files use `_seg_gaze.csv` or `_rating_gaze.csv`. Their first line is `Calibration_Accuracy,<score>`; the second line is:

```text
Time(ms),Gaze_X,Gaze_Y,On_Video,On_Function_Bar,On_Time_Bar,Others
```

Coordinates are browser viewport pixels; the remaining columns indicate interface regions. Gaze samples are collected while media playback is active. Treat the calibration line as metadata rather than a normal table row when importing into external software. The browser layout can change region membership.

Filename suffixes are used by automatic analysis, so preserve `_seg.csv`, `_rating.csv`, `_seg_gaze.csv`, and `_rating_gaze.csv`.
