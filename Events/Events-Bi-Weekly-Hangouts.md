_Bi-weekly QIICR hangouts are scheduled every 1st and 3rd Monday of the month at 10:00 Eastern time_

## 2013

### Nov 18, 2013: Hangout 2
* Go over action items from last call
* Discuss ideas for site-specific DBP implementation/use case work
* Discuss general use case template structure, with David's Clinical trial results template ([[pdf|http://www.bestbuy.com/site/c310-webcam/9926783.p?id=1218196190992&skuId=9926783&st=web%20camera&cp=1&lp=1]] and [[doc|http://www.bestbuy.com/site/c310-webcam/9926783.p?id=1218196190992&skuId=9926783&st=web%20camera&cp=1&lp=1]]) as a starting point. Abbreviated version/notes compiled by @fedorov are [[here|https://docs.google.com/document/d/11HzN_nCgtU-EgvAiOD8A2gujjW50Npt7NegydrzE1MY/edit?usp=sharing]]

#### Questions:
* The DICOM-2013-03-19 Minutes document topic 9 refers to XML encoded versions of Parts 3 and 16.  Where are those files posted?
* Does an XML or other computable version of the tables in ClinicalTrialsResults_20111123_QIBA exist?
* Are SR Templates expressible as [[XML Schemas|http://www.w3.org/XML/Schema]] or [[Schematron|http://en.wikipedia.org/wiki/Schematron]]?

### Nov 4, 2013: Hangout 1
#### Agenda
* all team members to review the kick-off meeting materials and the standing issues and be ready to discuss the deadlines
* establish tentative deliverables for year 1 for all participants
* review the structure of the wiki

Proposed 1st year deliverables:

1. Site-specific workflow development: (1) in collaboration with the clinical user, develop a mock design of the workflow as it should be implemented in Slicer; (2) document describing the organization of the data produced by the workflow/analysis pipeline to drive the structured report development.

2. Identify a small data exchange use case (a subset of the data captured: a segmentation, parametric map, QA support) and implement a DICOM compliant solution in 3D Slicer to support it.

3. Identify an analysis component of the workflow and contribute as an extension to 3D Slicer.

#### Results
* 1st year deliverables agreed upon
 * mock design: each DBP develops independently, review initial designs at SLC project week (Jan 6-11 2014)?
 * data organization document: @fedorov to work on the initial outline, will review at the next call
 * data exchange use case: will need support in Slicer/DCMTK; @michaelonken will need to know the details of the use case to estimate the work, DICOM Segmentation object support in DCMTK will definitely be needed
 * will update industry contacts as development progresses to stimulate support in commercial tools
* Data sharing
 * ideally, would prefer to share data using TCIA as it undergoes rigorous curation procedure
 * can use [[XNAT Central|http://central.xnat.org]] for reduced delays in sharing data (easier submission process, no fees, Slicer interface is available)

#### Action items
* BWH, MGH and Iowa: populate DBP wiki pages with initial content (follow BWH outline); prepare specific ideas about data exchange use case and processing step use case
* @fedorov: prepare high-level outline for DBP use case description document; setup mailing list; fix links to the presentations on the kickoff event page; try to clarify the details about TCIA paid storage services; coordinate with Tina Kapur a QIICR dedicated phone call for SLC planning
* @pieper: work on integrating DICOM header viewer into CTK/Slicer at CTK Hackfest in London