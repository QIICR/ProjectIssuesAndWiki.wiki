## Objective
Explore the use of DICOM enhanced storage objects for exchange of multi-dimensional datasets used by QIN projects.

Support the following workflow: multi-slice DICOM (3d or 4d) -conversion-tool-> multiframe DICOM -read-> Slicer -write-> multiframe DICOM

## Specific tasks
1. Evaluate support provided for DICOM enhanced storage by various libraries (GDCM, dicom3tools, DCMTK, Slicer, ITK, Matlab)
2. Identify sample datasets
3. Create enhanced storage objects from relevant QIN datasets (3d and 4d datasets, BWH DBP)
4. Test and debug ITK IO pipeline support of enhanced storage DICOM objects (MRI only for now)

## Status
#### Checking NEMA enhanced SOPs
NEMA has provided sample enhanced multiframe MR and CT SOPs which can be used to study enhanced storage type. The files can be obtained from [NEMA](ftp://medical.nema.org/MEDICAL/Dicom/Multiframe/) or [Midas](http://slicer.kitware.com/midas3/item/123017). A list of all images and their features are available [here](https://docs.google.com/spreadsheet/ccc?key=0AgWRBrlLrFPzdEctRjIxVjhOb2RRa1djbWV5T2Fac3c&usp=sharing). Meta data for some of the files  were acquired by [pydicom 0.9.8](https://code.google.com/p/pydicom/) and put here for checking:

* File Name: CKN_1 ([meta-data](https://github.com/mehrtash/dcmdump/blob/master/CKN_1_dump.txt))
* File Name: KNEE3D ([meta-data](https://github.com/mehrtash/dcmdump/blob/master/KNEE3D_dump.txt))

#### Testing available tools for converting single frame files to multiframe and vice versa
##### Available tools:
* [gdcmtar](http://gdcm.sourceforge.net/html/gdcmtar.html) from [GDCM](http://sourceforge.net/projects/gdcm/) library (code: [gdcmtar.cxx](https://github.com/malaterre/GDCM/blob/master/Applications/Cxx/gdcmtar.cxx))
* [dcmulti](https://github.com/mehrtash/dcmdump/blob/master/dcmulti-man.txt) from [dicom3tools software](http://www.dclunie.com/dicom3tools.html) (code: [dcmulti.cc](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc))
    * Highlights from code:
        * [Step 1](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc#L4541-4690): reading image files
        * [Step 2](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc#L4776-4836): scan through attribute values that were tracked for each frame and identify the temporal positions
        * Capture stuff for each frame: [here](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc#L5561-6088)
        * attributes required to have constant values for all image files: [here](https://github.com/mehrtash/dcmdump/blob/master/dcmulti.cc#L4885-5317)

* [emf2sf](https://github.com/dcm4che/dcm4che/tree/master/dcm4che-tool/dcm4che-tool-emf2sf) from [dcm4che](http://www.dcm4che.org/) (code: [Emf2sf.java ](https://github.com/dcm4che/dcm4che/blob/master/dcm4che-tool/dcm4che-tool-emf2sf/src/main/java/org/dcm4che/tool/emf2sf/Emf2sf.java))

##### Data for tests
The following seven image sets were selected for testing the tools:
* SET-1-Phantom-MR: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-1-Original-First-File.txt)
* SET-2-Phantom-CT: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-2-Original-First-File.txt)
* SET-3-QIN-PROSTATE-01-0001-000003:[meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-3-Original-First-File.txt) (localizer)
* SET-4-QIN-PROSTATE-01-0001-000003: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-4-Original-First-File.txt) (T1 axial)
* SET-5-QIN-PROSTATE-01-0001-000003: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-5-Original-First-File.txt) (DCE axial)
* SET-6-T1-BRAINIX: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-6-Original-First-File.txt)
* SET-7-KNEE3D: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-7-Original.txt)

The above data sets are available for download [here](http://slicer.kitware.com/midas3/download/item/123764/Datasets-for-multiframe-test.zip) at Miads.

##### Test #1: Multiframe from single frames using gdcmtar
[gdcmtar](http://gdcm.sourceforge.net/html/gdcmtar.html) was used to create the following enhanced multiframe files:
* SET-1 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-1-gdcmtar-out.txt)
* SET-2 output: the current version of gdcmtar only works with MR storage type and does not support CT.
* SET-3 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-3-gdcmtar-out.txt)
* SET-4 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-4-gdcmtar-out.txt)
* SET-5 output: stopped by error: `Problem with IOP discrimination`
* SET-6 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-6-gdcmtar-out.txt)

Test #1 files are available for download [here](http://slicer.kitware.com/midas3/download/item/123762/Test-2-outputs.zip) at Miads.

##### Test #2: Multiframe from single frames using dcmulti
[dcmulti](https://github.com/mehrtash/dcmdump/blob/master/dcmulti-man.txt) from [dicom3tools](http://www.dclunie.com/dicom3tools.html) was used to create the following enhanced SOP instances. The images were sorted by the attribute ImagePositionPatient:


`dcmulti path/to/files/[0-n]* -v -sortby ImagePositionPatient > output.dcm`
* SET-1 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-1-dcmulti-out.txt)
* SET-2 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-2-dcmulti-out.txt)
* SET-3 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-3-dcmulti-out.txt)
* SET-4 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-4-dcmulti-out.txt)
* SET-5 output: [meta-data](https://github.com/mehrtash/dcmdump/blob/master/SET-5-dcmulti-out.txt)
* SET-6 output: stopped by error: `file open for read failed`

Test #2 files are available for download [here](http://slicer.kitware.com/midas3/download/item/123763/Test-2-dcmulti-outputs.zip) at Miads.

#### Create a 4D multi-frame SOP instance from 2D single-frame SOPs using DCMTK library
Steps for application:

1. Read a series of dicom single-frame images.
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
  * [dcmcheck](http://dicom.offis.de/dcmcheck.php.en) from DCMTK: 

## Sample Datasets
1. [GDCM wiki sample dataset page](http://gdcm.sourceforge.net/wiki/index.php/Sample_DataSet)
2. [OsiriX DICOM image sets](http://www.osirix-viewer.com/datasets/)
3. [Central XNAT public projects](https://central.xnat.org/app/template/Index.vm)
4. [NEMA DICOM Multiframe sample data](ftp://medical.nema.org/MEDICAL/Dicom/Multiframe/)

## References
1. [Supplement 49: Enhanced MR Image Storage SOP Class](ftp://medical.nema.org/medical/dicom/final/sup49_ft.pdf)
2. [Supplement 58: Enhanced CT Image Storage SOP Class](ftp://medical.nema.org/medical/dicom/final/sup58_ft2.pdf)
3. [Clunie D., Erickson B.J.  The New Enhanced Multiframe CT and MR DICOM Objects] (http://www.dclunie.com/papers/SS3DICOMObjectsSyllabus.pdf)
4. [Supplement 157: Multi-frame Converted Legacy Images](ftp://medical.nema.org/medical/dicom/final/sup157_ft2.pdf)