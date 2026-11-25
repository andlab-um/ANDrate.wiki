# Post-rating analysis

## Loading data

Automatic mode lists folders under the local `data/` directory and reads matching files from the selected folder. It does not recursively search arbitrary nested directories. Manual mode accepts separate segmentation, rating, and gaze inputs. Match participant prefixes across modalities and keep stimuli separate. Ensure current axis names, ranges, and one/two-dimensional settings match collection.

## Group ratings and ISC

Group means combine available ratings at identical millisecond timestamps. No temporal interpolation is performed. The number of contributing participants can vary with time. Use consistent sampling intervals and inspect missing coverage.

ISC is run using a leave-one-out Pearson correlation: each participant is compared with the available mean of other participants at shared timestamps. At least two participants are needed. Constant or insufficient data can yield undefined correlations. 

## Boundary consensus

The default window is 4 seconds and the overlap threshold is 50%. The implementation sorts boundaries and builds clusters by iteratively adding unused boundaries within the window of the evolving mean. The representative time is the cluster mean. Overlap counts distinct participants; repeated boundaries from one participant can still influence the cluster mean.

## Gaze summaries

Calibration scores and the proportion of samples assigned to interface regions support descriptive quality checks. 

## Export

Depending on selected analyses, exports can include `GroupMean_Rating.csv`, `ISC_Results.csv`, `Calibration_Accuracy.csv`, `Attention_Region_Distribution.csv`, `Group_Consensus_Boundaries.csv`, `Summary_Averaged_Rating.csv`, and `Summary_Boundaries.csv`. Allow multiple downloads if the browser asks. Preserve raw files alongside derived outputs.

## Interface reference

![Local interface](https://github.com/andlab-um/ANDrate/blob/main/readme_files/visualization.png)
