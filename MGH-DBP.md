Here are a list of projects to be explored:

a. Motion correction between frames - 
- should this be incorporated into the PkModeling module or a separate its own separate? 

b. We use a double-echo pulse sequence and correct for R2*. This is important for our analysis.
- should this be incorporated into the PkModeling module or a separate its own separate?

c. Automatic AIF (using our algorithm)

d. Population AIF -select model

e. Blind AIF
 
For c,d,e -
Input: time series. 
Output: DoubleArray data structure of Slicer that keeps time-resolved contrast agent concentration recovered by the algorithm. PkModeling already allows to prescribe AIF defined as DoubleArray as input.
 
f. Non-Tofts models
- this does fit into the extension of the PkModeling module. 

This work should be accompanied by a discussion of how the architecture of PkModeling could be modified to allow registering new models as libraries, without having to modify the main extension.
 
g. T1 maps - would like to incorporate the ability to use the T1 maps

PkModeling has a separate filter for converting signal intensity into concentrations, this might be a good place to add this as an extra feature, and possibly also for the AIF concentration conversion.