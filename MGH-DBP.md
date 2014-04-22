# Q1 Progress Report 

## DCE
### Completely automated DCE module with fixed T1 (in tissue and blood), population AIF
Completed.  An AIF can be specified, computed through a region of interest, and now also via a population AIF based upon [Parker, 2006](http://www.ncbi.nlm.nih.gov/pubmed/17036301).  We have currently batch processed a clinical trial dataset which has 42 patients with anywhere from 5 to 35 visits (over 540 DCE datasets).


### DCE module support for 4D nifti
There is no support currently built into the module, which currently requires NRRD as the input format.  [SimpleITK](http://www.simpleitk.org) and [Nibabel](http://nipy.org/nibabel) are currently used in a preprocessing step to convert from NIfTI to NRRD.  This is a fairly simple and quick process. 

### Automated AIF detection
No progress.

# Further Topics to Explore
1. BAT detection could be improved. -
- The bolus arrival time detection can be fooled by small spikes in the signal.  Using some sort of smoothing could help (Savitzky-Golay filtering is implied but not implemented in the current code base).
2. DCE DRO dataset validation. -
- The results of validating the PkModeling module on the DCE DRO are ok, but could be better.  [A paper by Morgan](http://www.ncbi.nlm.nih.gov/pubmed/15390235) outlines a couple of schemes for improving the module's accuracy.
3. Motion correction between frames -
- should this be incorporated into the PkModeling module?  We currently use FSL's **mcflirt**.  Yangming Ou (MGH) is investigating a new method for joint registration and estimation for DCE.
4. We use a double-echo pulse sequence and correct for R2\*. This is important for our analysis.
- should this be incorporated into the PkModeling module?  As part of the current batch processing, the PkModeling module is run on both echo1 and echo2, and then a small Python program performs R2\* correction before the PkModeling is run for a third time.
5. Blind AIF
- Input: time series. Output: DoubleArray data structure of Slicer that keeps time-resolved contrast agent concentration recovered by the algorithm. PkModeling already allows to prescribe AIF defined as DoubleArray as input.
6.  Non-Tofts models
- this does fit into the extension of the PkModeling module.  This work should be accompanied by a discussion of how the architecture of PkModeling could be modified to allow registering new models as libraries, without having to modify the main extension. 
7.  T1 maps - would like to incorporate the ability to use T1 maps
- PkModeling has a separate filter for converting signal intensity into concentrations, this might be a good place to add this as an extra feature, and possibly also for the AIF concentration conversion.

# Technical Details To Be Taken Care Of
1. Rebase github repository on top of Jim Miller's upstream repository to get all change history into our repository.
