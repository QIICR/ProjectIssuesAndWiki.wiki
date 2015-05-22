### Submit BAT paper

### DICOM browser issues
* Delete series capability and popup menu: http://www.na-mic.org/Bug/view.php?id=3792 - effort: moderate, priority: high
* Warn the user about the warnings for loadable in Simple mode: http://www.na-mic.org/Bug/view.php?id=3726 - effort: moderate

### Slicer annotations
* In-slice annotations: http://www.na-mic.org/Bug/view.php?id=3998 - effort: minimal
* Orientation figure: http://www.na-mic.org/Bug/view.php?id=2935 - effort: moderate, priority:moderate

### DWModeling
* R^2 for subset of b-values: https://github.com/SlicerProstate/SlicerProstate/issues/2

### PKModeling
* Heuristics to help with discarding invalid BAT values
 * account for AIF BAT in the search process
 * consider the use of averaged ROI curve after discarding voxels with low uptake to constraint the search
 * add the option to prescribe S0 map and output S0 map generated

### Prostate segmenter
* resolve the issue related to ordering of split directions in patient space
* https://github.com/mehrtash/ProstateSegmenter