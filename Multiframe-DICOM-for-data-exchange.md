### Objective
Explore the use of DICOM enhanced storage objects for exchange of multi-dimensional datasets used by QIN projects.

Support the following workflow: multi-slice DICOM (3d or 4d) -conversion-tool-> multiframe DICOM -read-> Slicer -write-> multiframe DICOM

### Specific tasks
1. Evaluate support provided for DICOM enhanced storage by various libraries (GDCM, dicom3tools, DCMTK, Slicer, ITK, Matlab)
2. Identify sample datasets
3. Create enhanced storage objects from relevant QIN datasets (3d and 4d datasets, BWH DBP)
4. Test and debug ITK IO pipeline support of enhanced storage DICOM objects (MRI only for now)

### Status