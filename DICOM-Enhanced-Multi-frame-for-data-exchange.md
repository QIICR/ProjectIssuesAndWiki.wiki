## Objective
Explore the use of DICOM enhanced storage objects for exchange of multi-dimensional datasets used by QIN projects.

Support the following workflow: multi-slice DICOM (3d or 4d) -conversion-tool-> multiframe DICOM -read-> Slicer -write-> multiframe DICOM

## Specific tasks
1. Evaluate support provided for DICOM enhanced storage by various libraries (GDCM, dicom3tools, DCMTK, Slicer, ITK, Matlab)
2. Identify sample datasets
3. Create enhanced storage objects from relevant QIN datasets (3d and 4d datasets, BWH DBP)
4. Test and debug ITK IO pipeline support of enhanced storage DICOM objects (MRI only for now)

## Status

### Available tools for single-frame to multi-frame conversion and v.v.
* [MultiFrameImageFactory](http://www.dclunie.com/pixelmed/software/javadoc/com/pixelmed/dicom/MultiFrameImageFactory.html) from [pixelmed](http://www.dclunie.com/pixelmed/software/)
  * Usage example: `java  -cp pixelmed.jar  -Xms512m -Xmx512m -Djava.awt.headless=true com.pixelmed.dicom.MultiFrameImageFactory  ${inputPath} ${outputPath}`
  * [SetOfFrameSets](http://www.dclunie.com/pixelmed/software/javadoc/com/pixelmed/dicom/SetOfFrameSets.html)
    * Usage example: `java  -cp pixelmed.jar  -Xms512m -Xmx512m 
-Djava.awt.headless=true com.pixelmed.dicom.SetOfFrameSets  ${inputPaths}`
* [dcmulti](https://github.com/mehrtash/dcmdump/blob/master/dcmulti-man.txt) from [dicom3tools software](http://www.dclunie.com/dicom3tools.html) (code: [dcmulti.cc] (https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc)) **WARNING:** the use of this tool is strongly discouraged by its author David Clunie. Quoting from private communication with David:
> I have an ancient "dcmulti" tool that does a similar job, but it is pretty horrible, and I extensively hacked it to produce the NEMA multiframe test CT and MR objects many years ago ... I have not updated it to clean up its output or to add specific support for the new Sup 157 SOP Classes. It might be a source of interest in terms of how NOT to write a tool to do this :)
> 
> I see from the Wiki page that someone has already made the mistake of trying to use my horrible dcmulti tool :)
  * Usage example: `dcmulti path/to/files/[0-n]* -v -sortby ImagePositionPatient > output.dcm`
* [gdcmtar](http://gdcm.sourceforge.net/html/gdcmtar.html) from [GDCM](http://sourceforge.net/projects/gdcm/) library (code: [gdcmtar.cxx](https://github.com/malaterre/GDCM/blob/master/Applications/Cxx/gdcmtar.cxx))
 * [emf2sf](https://github.com/dcm4che/dcm4che/tree/master/dcm4che-tool/dcm4che-tool-emf2sf) from [dcm4che](http://www.dcm4che.org/) (code: [Emf2sf.java ](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-emf2sf/src/main/java/org/dcm4che/tool/emf2sf/Emf2sf.java))

### Multi-frame Instances for BWH QIN sample data

**Conversion using dcmulti**

* Replicate ImageOrientationPatient to be consistent for all frames (deviations on the order of numerical precision will result in frames not treated as corresponding to a single multi-frame object) ([helper script](https://github.com/fedorov/DICOMScripts/blob/master/replicateTag.py))
* conversion of prostate DCE sequence:

    dcmulti -derivedurationfromtiming -makestack -temporalposition \
     -dimension StackID FrameContentSequence \
     -dimension InStackPositionNumber FrameContentSequence \
     -dimension TemporalPositionIndex FrameContentSequence \
     -sortby ImagePositionPatient \
     -of /tmp/PkModeling_verification_Case1_DCE_series_mf_\
     dcmulti.dcm PkModeling_verification/Case1/DCE_series/*.dcm

* conversion of prostate T2w sequence:

    dcmulti -sortby -makestack ImagePositionPatient \
     -dimension StackID FrameContentSequence \
     -dimension InStackPositionNumber FrameContentSequence \
     -of t2_dcmulti.dcm 5-T2_AX/*dcm

Issues:

1. UIDs are not initialized, since no valid root UID is available - fixed by using 2.25.* (fixup tool below). Is this a proper way to address it?
2. SOP Class is EnhancedMR, not Legacy converted - Legacy converted is not recognized by David's tools - added IOD to Pixelmed (TODO look in more detail)
3. Additional issues identified during validation by Pixelmed/DicomImageViewer and dciavdfy - need to fix / check if those can be taken care of by using legacy converted
4. DCMTK reader fails to read multiframe, since pixel spacing is encoded in per-frame functional group, and the DCMTK IO does not handle this case. GDCM can read, but only if the frames are ordered by ImageOrientationPatient. Z spacing is derived from IPP, but if frames are not in IPP order, no re-ordering is done ([source code](https://github.com/malaterre/GDCM/blob/master/Source/MediaStorageAndFileFormat/gdcmImageHelper.cxx#L162)). 4d multiframe is not read by either DCMTK or GDCM readers.
5. Both GDCM and DCMTK fail to read LegacyConvertedEnhancedMRImageStorage SOP class

* Post-conversion fixups and ITK IO tests: https://github.com/fedorov/MultiFrameTests
* Pixelmed legacy converted enhanced MR storage IOD added [here](https://github.com/fedorov/pixelmed-fork/commit/cc8778731d306cd79f67a72068d82353c9fd6e6e)
 
Converted BWH-QIN sample datasets: http://slicer.kitware.com/midas3/folder/1999 (no errors on validation with pixelmed validator).

## Sample Datasets
### Multiframe
* [NEMA DICOM Multiframe sample data](ftp://medical.nema.org/MEDICAL/Dicom/Multiframe/) (features [spreadsheet](https://docs.google.com/spreadsheet/ccc?))
* Vendor-supplied samples 
  * [Philips](https://mail.google.com/mail/u/0/#inbox/142dfb851da64cf2) 
  * [Siemens](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG02/Enhanced-XA/) 
  * [GE](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG12/EnhancedVolume/) 
  * [GE BreastTomo](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG15/BreastTomoImage/)
* [Toshiba CT brain perfusion](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG21/Toshiba/Toshiba_EnhancedCT_PerfusionBrain.tar.bz2) (not 100% DICOM compliant, but pretty close, has each time slice in separate instance/file i.e., set of 3D objects rather than 1 4D object)
* [Vegetables - Philips](http://www.insight-journal.org/midas/collection/view/194)

### General Purpose
1. [GDCM wiki sample dataset page](http://gdcm.sourceforge.net/wiki/index.php/Sample_DataSet)
2. [OsiriX DICOM image sets](http://www.osirix-viewer.com/datasets/)
3. [XNAT Central public projects](https://central.xnat.org/app/template/Index.vm)

## References
1. [Supplement 49: Enhanced MR Image Storage SOP Class](ftp://medical.nema.org/medical/dicom/final/sup49_ft.pdf)
2. [Supplement 58: Enhanced CT Image Storage SOP Class](ftp://medical.nema.org/medical/dicom/final/sup58_ft2.pdf)
3. [Clunie D., Erickson B.J.  The New Enhanced Multiframe CT and MR DICOM Objects] (http://www.dclunie.com/papers/SS3DICOMObjectsSyllabus.pdf)
4. [Supplement 157: Multi-frame Converted Legacy Images](ftp://medical.nema.org/medical/dicom/final/sup157_ft2.pdf)
5. [[Dec 16, 2013 hangout discussion minutes|https://github.com/QIICR/ProjectIssuesAndWiki/wiki/Events-Bi-Weekly-Hangouts#minutes]]
6. [[IHE Diffusion Profile|http://wiki.ihe.net/index.php?title=MR_Diffusion_Imaging]]
7. [[IHE Perfusion Profile|http://wiki.ihe.net/index.php?title=CT/MR_Perfusion_Imaging]]
8. [[Proposed changes to IHE Perfusion Profile|https://groups.google.com/group/ihe-rad-tech/attach/d47c347a0b5c5b7c/CP-RAD-221-PC.zip?part=8]] (affects organization 3D/4D, currently out for ballot, will be adopted)