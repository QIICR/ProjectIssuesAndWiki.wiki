### DICOM Browser Improvements
* ~~Allow auto-examine in the DICOM browser~~
 * Status: Modifying default plugins behavior: (https://github.com/Slicer/Slicer/pull/122)
* ~~Efficient use of widget space.~~
* ~~Hide advanced options for general users.~~
* ~~Select individual studies to retrieve in PACS query.~~
 * Status: Merged in CTK and updated in Slicer(https://github.com/commontk/CTK/pull/437)
* ~~Examine for loading button is disabled when clicking on a patient in the DICOM browser~~
 * ~~Select all of the studies when a patient is selected~~
 * status: Merged in CTK and updated in Slicer (https://github.com/commontk/CTK/pull/443)
* ~~"View Header" button work before "Examine Studies" is run~~.
* ~~Metadata viewer improvements:~~
 * ~~fix memory leak~~
 * ~~file spin box added~~
 * ~~file slider single step set to 1~~
 * ~~changed the order of columns in dicom table to: Tag, Attribute, value, VR, Length~~
 * ~~search the tag in dicomlookup.com~~
 * ~~Add copy file path to the clipboard.~~
  * ~~User's wish: Provide a "Copy series directory" menu item in the context menu under the series view. In various cases we need to get the directory path to do operations in DicomToNRRD, or software other than Slice~~
 * Status: wait to merge in CTK and then Slicer (https://github.com/commontk/CTK/pull/448)
* Local database maintenance tool.
 * updating the tag cache.
 * generating thumbnails.
* Copy/link options for import action.
* Remove from local database confirmation.
* Add a verification (C-Echo ) tool.
* Consider export option.
* Very few patients, studies, series are visible in the DICOM browser
 * add combobox to change the density of table views
  * Received comments on pull request. Some modifications needed (https://github.com/commontk/CTK/pull/438)
*  Crash after query DICOM server with no filter 
* Kill previous storescp processes when starting slicer 
* DICOM retrieve should start listener 
* Cannot delete data from DICOM database using context menu
* Add dialog box for confirming delete action.
* make the 'copy on import' checkbox more obvious on dicom import dialog
 * Copy/link options for import action.
 * Copy as default. 
 * Dialog box confirming import type: copy or link.

### 2D Slice Corner Annotations
Git branch: https://github.com/mehrtash/Slicer/tree/Slice-Annotations
### Color Bar
### Scale Bar
### CTK wizard widget
### Direct editing of multivolume node in Slicer Editor