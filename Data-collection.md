# Data collection

## Event segmentation

Space toggles playback. Press B to add a boundary at the media timestamp rounded to the configured interval. Duplicate rounded timestamps are ignored. The initial boundary is zero. Exported events are intervals between consecutive boundaries; mark a final boundary to include the last interval. The current implementation does not automatically append the media duration. Select an event to seek to its start. The context menu supports editing labels and deleting boundaries. 

## Continuous rating

Click or drag within the rating canvas to change the current rating. Arrow keys adjust the rating in steps of 2% of the configured range. Space toggles playback. Recording pauses with playback; samples use rounded media timestamps. Returning to an earlier time can replace a previously recorded rating at the same timestamp. Use consistent playback instructions for all participants.

## Save and verify

Export provides CSV downloads and requests a server-side copy. Save-and-exit uses server-side saving. Check the relevant `data/` folder before closing.

See [file schemas](Eye-Tracking-and-Data) for exported columns.

## Interface reference

![Local interface](https://github.com/andlab-um/ANDrate/blob/main/readme_files/segmentation.png)

Screenshot shows the interface before data are loaded.
