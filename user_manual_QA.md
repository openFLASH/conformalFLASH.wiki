# Plan analysis using independent dose engine

The function `functions\flashCaptain\fC_planValidator.m` loads a ConformalFLASH treatment plan computed by the Raystation and compute the dose delivered to the target using an independent dose engine (MCsquare). It alsoe compute the dose rate in the selected RT structures.
Then, the function `functions\flashCaptain\fC_ClinicalIndicators.m` computes the specified clinical indicators (D95, V20,...) on the selected strcutures.

There is an exmaple of script launching the computation in `scripts\test\test_fC_planValidator.m`.

In this section, we describe how to configure and run the script.

## Configuration in JSON files

Create a JSON file with the information about the data.
there is an exmaple of JSON file in  `scripts\test\fC_planValidator.json`.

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
|RTstruct / DRCritical_ROIs|Name of the RT structs to include in the trajectory optimisation|
|RTstruct / TargetROI | Name for target region of interest (ROI). This is typically the PTV.  |
|RTstruct / ExternalROI | Name for external ROI. This is the body contour.  |
|DoseRate||
|DoseRate / Dref |	Dose (Gy) threshold. The median or average dose rate are computed using voxels receiving a dose larger than ‘Dref’.|

## Compute dose and dose rate

Once the JSON file is created, define the path and file name of the JSON file in the test script `scripts\test\test_fC_planValidator.m`.
In Matlab, launch the test script.
