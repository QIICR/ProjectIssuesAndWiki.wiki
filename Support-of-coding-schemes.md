### Objective

It will be important to provide a capability for the user to quickly locate codes while creating structured reports, introduce new codes, and easily create and share private coding schemes as necessary.

### Background

DICOM supports [a number of coding schemes](http://medical.nema.org/dicom/2013/output/chtml/part16/chapter_8.html). These include a subset of [SNOMED-CT](http://www.ihtsdo.org/snomed-ct/) (SRT coding scheme), and codes that were not found in the commonly used terminologies (at least, at the time they were introduced to the standard) in DCM coding scheme. The reason for selecting a subset of SNOMED for inclusion in DICOM is because SNOMED provides several approaches to encode the same thing (e.g., DICOM always prefers "Structure of [...]" codes vs "Entire [...]", and also SNOMED codes included in the standard do not require any license for DICOM users.

While selecting a specific code, it is important to consider the context where that code is defined in the standard. For example, (111462,DCM,"Solid mass") is defined in the context of ultrasound measurements (which, by the way, is not obvious for the user that looks up the term in the [DICOM Part 16 Annex D](http://medical.nema.org/dicom/2013/output/chtml/part16/chapter_D.html#DCM_111462) containing the list of DCM definitions, unless they also search for the context groups in which the code is used, in this case CID 6064 "Ultrasound Findings for Breast", http://medical.nema.org/dicom/2013/output/chtml/part16/sect_CID_6064.html). Clearly, the Annex D definition of "A tumor or lesion" is also completely inadequate, since it fails to mention the "solid" versus "cystic" distinction.

Several existing resources are available for looking up codes:
* [UMLS Metathesaurus](http://www.nlm.nih.gov/research/umls/knowledge_sources/metathesaurus/): allows to search several terminologies, such as Radlex, SNOMED, MESH. Has a nice autocompletion feature.
* [BioPortal](http://www.bioontology.org/wiki/index.php/Main_Page): includes DCM coding scheme (added by David), supports programmatic search, does not require login or license

### Use cases we need to support

1. Code exists in DICOM, user needs to look up that code quickly, either constrained to a certain context, or not. We could probably support this by programmatic interaction with the existing repositories, and can also have a separate instance for just DICOM included terms (the set of those codes is rather small).
2. Code does not exist in DICOM, suitable code needs to be located in the external resources. Possibly, this lookup should guide user to select the relationship/group for that code. A private coding scheme should be populated automatically on the background (Slicer default coding scheme, or under Slicer/QIICR UID), and it should be possible to export that coding scheme for sharing with other users / proposing amendments to the standard.

### Resources
* BioPortal
 * http://www.bioontology.org/wiki/index.php/Main_Page
 * http://data.bioontology.org/documentation
 * http://sparql.bioontology.org/
