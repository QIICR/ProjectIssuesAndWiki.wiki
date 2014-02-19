#### Objective
Design a 3D Slicer extension for calculation of PET Standardized Uptake Value (SUV)

#### Specific Tasks
* Slicer CLI module for computing various types of SUV
* Add capability to save the calculated scale factors as DICOM RWV IOD
* Verify whether the types of SUVs that we need to encode are covered by the standard
* Implement importer for RWV in Slicer

#### Contributors
* Ethan Ulrich
* Markus Van Tol
* Reinhard R. Beichel
* Andrey Fedorov

#### References
* [Multi-vendor SUV calculation pseudo-code (from QIBA)](http://qibawiki.rsna.org/index.php?title=Standardized_Uptake_Value_%28SUV%29)
* PET units from DICOM PS3.16
![PET units from DICOM PS3.16](http://slicer.kitware.com/midas3/download/item/128647/DICOM-3.16-PETunits.png)