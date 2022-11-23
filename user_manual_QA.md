# Plan analysis using independent dose engine

The function `functions\flashCaptain\fC_planValidator.m` loads a ConformalFLASH treatment plan computed by the RayStation and compute the dose delivered to the target using an independent dose engine (MCsquare). It also compute the dose rate in the selected RT structures.
Then, the function `functions\flashCaptain\fC_ClinicalIndicators.m` computes the specified clinical indicators (D95, V20,...) on the selected structures.

There is an example of script launching the computation in `scripts\test\test_fC_planValidator.m`.

In this section, we describe how to configure and run the script.

## Configuration in JSON files

Create a JSON file with the information about the data.
There is an exmaple of JSON file in  `scripts\test\fC_planValidator.json`.

| **Field Name**  | **Description** |
| :----------- |  :----------- |
|files||
|files / planFileName | Path and file name of the DICOM RT ion treatment plan exported by the Raystation|
|files / rtstrcutFileName |Path and file name of the DICOM RT structure used to create the plan|
|files / CTname |Path and file name of the DICOM Ct scan used to create the plan|
|files / output_path |Path to the output folder where the computation results are saved|
|BeamProp||
|BeamProp / protonsBeamlet | Number of protons used by MCsquare in the computation of the dose influence matrix of each individual beamlets |
|BeamProp / protonsFullDose |Number of protons used by MCsquare in the computation of the dose in low resolution CT for the IMPT plan |
|BeamProp / protonsHighResDose | Number of protons used by MCsquare in the computation of the dose in high resolution CT with CEM|
|RTstruct||
|RTstruct / selected_ROIs|Name of the RT structs for which the dose rate is to be computed|
|RTstruct / DRCritical_ROIs|Name of the RT structs to include in the trajectory optimization|
|RTstruct / TargetROI | Name for target region of interest (ROI). This is typically the PTV.  |
|RTstruct / ExternalROI | Name for external ROI. This is the body contour.  |
|DoseRate||
|DoseRate / Dref |	Dose (Gy) threshold. The median or average dose rate are computed using voxels receiving a dose larger than ‘Dref’.|

## Compute dose and dose rate

Once the JSON file is created, define the path and file name of the JSON file in the test script `scripts\test\test_fC_planValidator.m`.
In Matlab, launch the test script `scripts\test\test_fC_planValidator.m`.

The plan, CT scan and RT struct are loaded. The dose is computed using the MCsquare dose engine. The dose rate maps are also computed.
The results are saved as DICOM files in the folder defined by the field `files / output_path`. The content of the output folder is described [here](https://github.com/openFLASH/conformalFLASH/wiki/results#folder-output_pathoutputsoutputs_beam1).


# Compare dose maps and dose rate maps

The function functions `\flashCaptain\fC_ClinicalIndicators.m` compare the properties of the dose map and dose rate maps computed by two different dose engines. The comparison is based on:
* **Clinical indicators** : The REGGUI function computing [clinical indicators](https://openreggui.org/git/open/REGGUI/wikis/logBasedQA/QA_indicators#clinical-indicator-specification-file) on the dose map and dose rate map is used. The clinical indicators are, for example, D95, V20,... If no JSON files defining indicator are provided, then the indicators are not computed.
* **DVH** : The dose volume histogram is computed for all the beams in the plan and all the RT structures set present in the RT strcut file
* **Gamma index** : The [gamma index](http://doi.org/10.1016/S1507-1367(10)60031-4) between the test map and a reference map is computed for for all provided beams

There is an example of script launching the computation in `scripts\test\test_fC_planValidator.m`.

## Configuration in JSON files

Create a JSON file with the information about the data.
There is an exmaple of JSON file in  `scripts\test\fC_planValidator_indicators.json`.

Several computation of indicator, gamma index and DVH can be done sequentially on different dose and dose rate maps. The fields "indicators" , "TESTMap" and "REFMap"  are vectors with the same length. The computation are repeated sequentially using the corresponding elements in all these vectors.

| **Field Name**  | **Description** |
| :----------- |  :----------- |
|files||
|files / planFileName | Path and file name of the DICOM RT ion treatment plan exported by the Raystation|
|files / rtstrcutFileName |Path and file name of the DICOM RT structure used to create the plan|
|files / CTname |Path and file name of the DICOM Ct scan used to create the plan|
|files / output_path |Path to the output folder where the computation results are saved|
|indicators| Vector with the path and file name of JSON file defining the different clinical indicators for the each computation set.
```
   "indicators" : [
                 "path & file name to the indicator JSON file for the 1st compuation set" ,
                 "path & file name to the indicator JSON file for the 2nd compuation set",
                 "" #It is possible to skip the ocmputation of the indicator in one set by using an empty string. Only gamma index and DVH will be computed
```
|


%         #Several computation of indicator, gamma index and DVH can be done sequentially on different dose and dose rate map
%         #For example, one on the dose maps and one on the dose rate map
%
%   "indicators" : [
%                 "path & file name to the indicator JSON file for the 1st compuation set" ,
%                 "path & file name to the indicator JSON file for the 2nd compuation set",
%                 "" #It is possible to skip the ocmputation of the indicator in one set by using an empty string. Only gamma index and DVH will be computed
%                 ],
%         #For each item of "indicators", there must be a corresponding item defining the test map (dose or dose rate).
%         #If there are several beams in one set, then the file name of each beam is to be provided
%   "TESTMap" : [
%                 [ #1st computation set
%                   "path & file name to dose (rate) map of the 1st beam for the 1st computation set"
%                 ],
%                 [ #2nd computation set
%                   "path & file name to dose (rate) map of the 1st beam for the 2nd computation set",
%                   "path & file name to dose (rate) map of the 2nd beam for the 2nd computation set"
%                 ],
%                 [ #3rd computation set
%                   "path & file name to dose (rate) map of the 1st beam for the 3rd computation set"
%                 ]
%               ],
%         #For each item of "indicators", there must be a corresponding item defining the reference map (dose or dose rate).
%         #If there are several beams in one set, then the file name of each beam is to be provided
%   "REFMap" :  [
%                 [ #1st computation set
%                   "path & file name to reference dose (rate) map of the 1st beam for the 1st computation set"
%                 ],
%                 [ #2nd computation set
%                   "path & file name to reference dose (rate) map of the 1st beam for the 2nd computation set",
%                   "path & file name to reference dose (rate) map of the 2nd beam for the 2nd computation set"
%                 ],
%                 [ #3rd computation set
%                   "path & file name to reference dose (rate) map of the 1st beam for the 3rd computation set"
%                 ]
%               ]
%   },
%
%  # PArameter of the gamma index computation
% "GammaIndex": {
%   "DistanceTolerance" : 3,
%   "DoseTolerance" : 3
%   }
%
% }
