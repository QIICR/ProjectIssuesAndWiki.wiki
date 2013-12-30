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
* [dcmulti](https://github.com/mehrtash/dcmdump/blob/master/dcmulti-man.txt) from [dicom3tools software](http://www.dclunie.com/dicom3tools.html) (code: [dcmulti.cc](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc))
  * Usage example: `dcmulti path/to/files/[0-n]* -v -sortby ImagePositionPatient > output.dcm`
* [gdcmtar](http://gdcm.sourceforge.net/html/gdcmtar.html) from [GDCM](http://sourceforge.net/projects/gdcm/) library (code: [gdcmtar.cxx](https://github.com/malaterre/GDCM/blob/master/Applications/Cxx/gdcmtar.cxx))
 * [emf2sf](https://github.com/dcm4che/dcm4che/tree/master/dcm4che-tool/dcm4che-tool-emf2sf) from [dcm4che](http://www.dcm4che.org/) (code: [Emf2sf.java ](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-emf2sf/src/main/java/org/dcm4che/tool/emf2sf/Emf2sf.java))

### Multi-frame Instance for DCE-MRI

Steps for application:

1. Read a series of DICOM single-frame images.
  * [Test](https://github.com/mehrtash/dcmtk-tests/blob/master/dcmDirectory/dcmDirectory.cpp) for reading a DICOMDIR file in DCMTK 
2. Keep the frames which have similar values for the shared tags and reject others:
  * TODO: identify list of checking tags (e.g. frame of reference, image orientation (patient) and so on)
3. Create a new enhanced or converted-legacy SOP instance.
4. Read the attributes from the single frame files and populate the enhanced/converted-legacy sop instance with the following attributes:
  * mandatory fields in the enhanced/legacy other than shared/per-frame fields
    * TODO: identify tags (e.g rows and columns)
  * shared functional group
    * TODO: identify tags (e.g image orientation (patient))
  * per-frame functional group
    * TODO: identify tags (e.g image position (patient))
  * Two possible option for reading and populating values: 
    * Use [findAndGetOFString()](http://support.dcmtk.org/docs/classDcmItem.html#4f250cfab77c67b9633e7f6c7ff48926) and   [PutandInsertString()](http://support.dcmtk.org/docs/classDcmItem.html#8f9ee0ebc9f2e6925abc0bdba8919ddc) methods to read and insert values into the multi-frame dataset.
    * Use  [dcm2xml] (http://support.dcmtk.org/docs/dcm2xml.html) to convert dicom sop into xml and then use xml tools to read and populate tags and then use [xml2dcm] (http://support.dcmtk.org/docs/xml2dcm.html) to convert back into DICOM
5. Read and concatenate the pixel data
  * [Test for concatenating pixel data in DCMTK](https://github.com/mehrtash/dcmtk-tests/blob/master/dcmMerge/dcmMerge.cpp)
6. Validate the DICOM SOP instance using validating tools.
  * [dciodvfy](http://www.dclunie.com/dicom3tools/dciodvfy.html) from dicom3tools 
  * [dcmcheck](http://dicom.offis.de/dcmcheck.php.en) from DCMTK

**Conversion using dcmulti**

* conversion of prostate DCE sequence:
    dcmulti -derivedurationfromtiming -makestack -temporalposition \
     -dimension StackID FrameContentSequence \
     -dimension InStackPositionNumber FrameContentSequence \
     -dimension TemporalPositionIndex FrameContentSequence \
     -of /tmp/PkModeling_verification_Case1_DCE_series_mf_\
     dcmulti.dcm PkModeling_verification/Case1/DCE_series/*.dcm

* conversion of prostate T2w sequence:
    dcmulti -makestack \
     -of t2_dcmulti.dcm 5-T2_AX/*dcm

Issues:

1. UIDs are not initialized, since no valid root UID is available - fixed by using 2.25.* (fixup tool below). Is this a proper way to address it?
2. SOP Class is EnhancedMR, not Legacy converted - Legacy converted is not recognized by David's tools ?
3. Additional issues identified during validation by Pixelmed/DicomImageViewer and dciavdfy - need to fix / check if those can be taken care of by using legacy converted
4. Both GDCM or DCMTK readers fail to read either 3d or 4d multiframe - is this because PixelSpacing is in SharedFunctionalGroupSequence>MRImagingModifierSequence>PixelMeasuresSequence ? Check if the same issue happens with the other sample datasets.

Post-conversion fixups and ITK IO tests: https://github.com/fedorov/MultiFrameTests
 
## Sample Datasets
### Multiframe
* [NEMA DICOM Multiframe sample data](ftp://medical.nema.org/MEDICAL/Dicom/Multiframe/) (features [spreadsheet](https://docs.google.com/spreadsheet/ccc?))
* Vendor-supplied samples 
  * [Philips](https://mail.google.com/mail/u/0/#inbox/142dfb851da64cf2) 
  * [Siemens](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG02/Enhanced-XA/) 
  * [GE](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG12/EnhancedVolume/) 
  * [GE BreastTomo](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG15/BreastTomoImage/)
* [Toshiba CT brain perfusion](ftp://medical.nema.org/MEDICAL/Dicom/DataSets/WG21/Toshiba/Toshiba_EnhancedCT_PerfusionBrain.tar.bz2) (not 100% DICOM compliant, but pretty close, has each time slice in separate instance/file i.e., set of 3D objects rather than 1 4D object) - 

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