# Existing Work

* David has collected all the data structure along with the basic conversion rules in PDF format
  * The [scripts and the PDF can be found here](https://github.com/QIICR/WorkingDocuments).

# Planning

* In January (-> Effort: a few days):
  * Discussion of use cases with QIICR team
  * Identification of user input required (directories and files to scan, info for MR Image Description Macro, maximum "parallelness jitter", ...)
  * Try mapping ideas to desired end user API
* End of February: Creation (partly generated from the Standard?) of default "profile" (Text? XML? JSON?) with attribute mappings (-> 4 weeks work)
   * Should list which MR attributes will go per default to which destination within the destination Enhanced MR, and the type (1, 1C, 2, ...) of the destination attribute (and source attribute for warnings/errors?)
   * Goal is to allow a) editing by user and b) re-use of similar profile with the same basic conversion engine (see below) for Legacy Enhanced CT or other conversions later
* End of June: Engine that performs conversion (-> 8 weeks)
  * Perform mapping based on profile (and decide what goes into shared and per-frame)
  * Handle those attributes which are not directly mapped (e.g. coding of anatomy)
  * Split into multiple Legacy Converted Enhanced MRs if required by underlying attributes (TODO: criteria? parallelness, ...)
  * Handle cases where pixel data needs to be adapted (bit depth, MONO1 versus MONO2, more?)
* End of August (-> ??? days / weeks): 
  * Integration with Slicer, testing and bug fixing 
* Before End of September: Merge into DCMTK master and DCMTK snapshot

* Bonus: If time and desired:
  * Automatic creation of dimensions / stacks
  * Bonus Functional Groups (not planned to be used in QIICR):
    * Pixel Value Transformation
    * Contrast/Bolus Usage
    * Respiratory Synchronization
  * Bonus Modules (not planned to be used in QIICR): 
    * Enhanced Contrast/Bolus
    * Respiratory Synchronization
    * Bulk Motion Synchronization
    * Specimen

# Open Implementation Questions

* Do we only need a convenient API to create the Legacy Converted Enhanced MR objects or also convenient getters() and setters() to access its data?
  * i.e. do we need an API like for existing modules in dcmiod and functional groups in dcmfg? In that case there is possible extra effort for adapting the existing code generator, and write the Legacy Converted Enhanced MR IOD class (only partially generated)
    * Missing modules in dcmiod: Clinical Trial Patient, Clinical Trial Study, Clinical Trial Series, MR Series, Contrast/Bolus, Cardiac Synchronization, Device, Enhanced MR Image
    * Missing functional groups in dcmfg: Referenced Image, Cardiac Synchronization, MR Image Frame Type, Unassigned Shared Converted Attributes, Unassigned Per-Frame Converted Attributes, Image Frame Conversion Source
* Perform DICOM hierarchy consistency checks? Patient info (ID, name, birth date, ...), Study info (UID, date, description, ...), Series level info, Image info like rows/cols, color model, bit depth, ...
* Take over private data? I guess yes (as noted in the standard)
* More questions in PDF from David (<inset link>)