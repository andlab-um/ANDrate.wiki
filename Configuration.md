# Configuration

## Participants and files

The filename pattern is `<prefix>Sub<ID>_<task>.csv`. For example, prefix `StudyA_`, ID `01`, and segmentation produce `StudyA_Sub01_seg.csv`. No underscore is inserted between the prefix and `Sub`. Use unique IDs and folders to avoid overwriting earlier exports. Keep one stimulus and consistent settings within an analysis folder.

Save File Name selects a subfolder inside `data/`. Save Configuration stores settings in browser localStorage; it does not create a portable configuration file. Record study settings separately. 

## Media

Upload through the configuration page, or place files in `uploads/` before refreshing the media list. Accepted extensions include mp4, avi, mov, mkv, webm, mp3, wav, m4a, aac, ogg, flac, wma, and opus. Test the exact stimulus and browser before collecting data.

## Sampling and axes

Segmentation Sampling Frequency is expressed in milliseconds and acts as a timestamp rounding interval for manually entered boundaries, not an automatic detector. The default is 1000 ms. Rating Sampling Frequency is also an interval in milliseconds (default 200 ms), so smaller values request more frequent samples. Browser scheduling does not guarantee laboratory timing precision.

Set dimension labels and numeric ranges before collection. Disable the Y axis for one-dimensional ratings. Match these settings when opening saved files in analysis, because analysis uses the current configuration.

## Eye tracking

Enable eye tracking to enter calibration before a task. The default calibration threshold is 60. See [Eye tracking and data](Eye-Tracking-and-Data).

## Interface reference

![Local interface](https://github.com/andlab-um/ANDrate/blob/main/readme_files/configuration.png)
