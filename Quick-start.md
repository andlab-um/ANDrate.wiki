# Quick start: a synthetic demonstration

1. Start ANDrate using [Installation](Installation).
2. Set subject prefix to `Demo`, subject ID to `01`, and Save File Name to `demo`.
3. Select it. Leave eye tracking off for this first run. Keep X = Valence and Y = Arousal, ranges −5 to 5, and rating sampling interval = 200 ms.
4. Save Configuration and select Event Segmentation. Space plays/pauses; B marks a boundary. Mark several boundaries, including a final boundary near the end. Export before leaving.
5. Return to configuration, retain the same media, and open Continuous Rating. Move the rating point by clicking/dragging; Space plays/pauses. Export after rating.
6. Check `data/demo/` for `DemoSub01_seg.csv` and `DemoSub01_rating.csv`.
7. To try group analysis once you have more than two subjects, open Post-Rating Analysis, use manual input and select both segmentation files and both rating files in `examples/analysis/`. Use the same two-axis names/ranges as above. Select the demonstration audio if prompted and run the desired analyses.
8. Inspect the output and export it. Browser settings may require allowing multiple downloads.

For an eye-tracking exercise, enable eye tracking in configuration, grant webcam permission, and complete calibration before the task.
