#### Objective
Design a 3D Slicer extension for calculation of quantitative features within regions of interest.

Source code: https://github.com/QIICR/Slicer-QuantitativeIndicesExt

#### Specific Tasks
* Develop tests and documentation.

#### Quantitative Indices
* Mean
* Variance
* Minimum
* Maximum
* Volume
* RMS - root-mean-square of grayscale values in region of interest
* Peak - maximum average gray value that is calculated from a 1 cubic centimeter sphere placed within the region of interest
* 1st Quartile - 25th percentile grayscale value in region of interest
* Median - 50th percentile grayscale value in region of interest
* 3rd Quartile - 75th percentile grayscale value in region of interest
* Upper Adjacent - first gray value not greater than 1.5 times the interquartile range
* Quarter 1 Distribution - percent of gray values that fall within the first quarter of the grayscale range within the region of interest
* Quarter 2 Distribution - percent of gray values that fall within the second quarter of the grayscale range within the region of interest
* Quarter 3 Distribution - percent of gray values that fall within the third quarter of the grayscale range within the region of interest
* Quarter 4 Distribution - percent of gray values that fall within the last quarter of the grayscale range within the region of interest
* Total Lesion Glycolysis (TLG) - tumor volume X mean grayscale value (SUV images)
* Glycolysis Quarter 1 - lesion glycolysis calculated from the first quarter of the grayscale range within the region of interest (SUV images)
* Glycolysis Quarter 2 - lesion glycolysis calculated from the second quarter of the grayscale range within the region of interest (SUV images)
* Glycolysis Quarter 3 - lesion glycolysis calculated from the third quarter of the grayscale range within the region of interest (SUV images)
* Glycolysis Quarter 4 - lesion glycolysis calculated from the last quarter of the grayscale range within the region of interest (SUV images)
* SAM - standardized added metabolic activity.  A background-corrected, partial volume independent version of TLG (SUV Images)
* SAM Background - intermediate value for calculation of SAM.  Estimates local background around region of interest (SUV Images)
* TODO: add i-th percentile?

Also consider encoding measures computed by the following ITK filters:
* http://www.itk.org/Doxygen/html/classitk_1_1LabelStatisticsImageFilter.html
* http://www.itk.org/Doxygen/html/classitk_1_1LabelGeometryImageFilter.html
* http://www.itk.org/Doxygen/html/classitk_1_1ShapeLabelObject.html

#### Uptake Regions
* Primary tumor
* Lymph nodes
* Reference regions - used for normalization
 * liver: spherical region
 * cerebellum - region or the whole thing
 * aortic arch (part of it, something where reader has confidence in, independently on the motion); may need to look at CT data to perform the measurement, but segmentation is done on PET
 * in clinical practice opposite side can be used as reference (not used in Iowa project)

Information we might want / need to encode:
* Reader information
* Site of the lesion/lymph node: primary cancer location is encoded in the database, but not the locations of lymph nodes
* Tool/method used for contouring
* Time needed for segmentation
* Iteration segmentation was done (each structure is segmented multiple times)

#### Contributors
* Ethan Ulrich
* Markus Van Tol
* Reinhard R. Beichel
* Andrey Fedorov

#### References
Mertens J, Dobbeleir A, Ham H, D’Asseler Y, Goethals I, Van de Wiele C. Standardized added metabolic activity (SAM): a partial volume independent marker of total lesion glycolysis in liver metastases. Eur J Nucl Med Mol Imaging. 2012;39(9):1441–8 [PDF (private folder of the QIICR Midas community - login required)](http://slicer.kitware.com/midas3/item/129798)
