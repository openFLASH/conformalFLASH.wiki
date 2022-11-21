The **Plan** module in the yaml file contains the optimization parameters for ConformalFLASH. The **Plan** module contains the following sub-modules:

 * **[Plan](https://github.com/openFLASH/conformalFLASH/wiki/plan#plan-parameters)** : Defines the general parameters for treatment plan optimization.
 * **[Spike](https://github.com/openFLASH/conformalFLASH/wiki/plan#spike-module-defines-the-conformalflash-energy-modulator)** :  The properties of the material used to manufacture the ConformalFLASH energy modulator (CEM) are defined in the ‘Spike’ module.
 * **[Beams](https://github.com/openFLASH/conformalFLASH/wiki/plan#the-beam-module)** : This module defines the properties of each treatment beam
 * **[OptFunction](https://github.com/openFLASH/conformalFLASH/wiki/plan#objective-function-in-optfunction-module)** : This module defines the different terms of the objective function to minimize.
 * **Opt4D** : Not used in the ConformalFLASH library

# Plan parameters

At the root of the Plan module, several parameters define how the computation output is managed.

| **Parameter** | **Description** |
| :----------- | :----------- |
| output_path | Define the folder where all the computation outputs are saved. If commented out, everything is written in inside the Data.folder/miropt_Plan.name folder |
| PlanExistentFile | When restarting a previous (normally or abnormally) stopped computation, this parameter defines the folder in which the intermediate results are stored. The first time a computation is launched, this field **must** be commented out (by placing '#' at the start of the line'). If the field is left commented out, every time the computation is restarted, the content of *output_path* will be deleted and the computation will restart from scratch. If you want to restart a previous partial computation, uncomment *PlanExistentFile* and define the same folder name as *output_path*. The computation will not restart from the start. ConformalFLASH will re-load the partial results saved in the folder *PlanExistentFile* to save computation time. |

Several parameters define the location of the data used by the MCsquare dose engine.

| **Parameter** | **Description** |
| :----------- | :----------- |  
|ScannerDirectory | Define the location of the file with the HU to stopping power calibration of the CT scanner. The field is the name of the folder containing the CT calibration files in the folder *plugins/openMCsquare/lib/Scanners/* |
|MaterialsDirectory | Full path to the folder containing the material definition for MCsquare. This is the full path to *plugins/openMCsquare/lib/Materials*. |
| BDL| Name of the text file with the definition of the beam data library used by MCsquare. The BDL file contains the definition of the range shifter material. The name of the BDL file allows the identification of the nozzle and range shifter properties. For example 'BDL_default_UN_Al_RangeShifter_tilted.txt' indicates that the BDL applied to a universal nozzle (UN) and the range shifter is made of aluminum (Al). The suffix 'tilted' indicates that the PBS spot is an ellipse with the main axis not aligned with the coordinate axes of the IEC gantry coordinate system. |
| BeamletsBy  | Algorithm used to compute the beamlets: Monte Carlo ('MCsquare')  |

Several parameter defines the list of output that the computation will generate.

| **Parameter** | **Description** |
| :----------- | :----------- |
|RidgeFilter |	Set to **true** in order to create a ConformalFLASH energy modulator for each beam. A plan with a single energy layer (at maximum energy) is created.  A range shifter is automatically added to the plan with the material defined in the *BDL*. |
|showGraph | If **true** : all the figures are displayed while the script is running. This is usefull for debugging purposes as it will display intermediate information while the program is running. If **false**, no figure is displayed while the script is running. Not displaying the figure will make the optimisation noticeably faster.|
|makeSTL |	**true** = export an [STL file](https://en.wikipedia.org/wiki/STL_(file_format)) to print the ConformalFLASH energy modulator (CEM). False = do not export the STL file. |
|ComputeCEMdose |	**true** = compute the dose distribution through the ConformalFLASH energy modulator (CEM), range shifter and aperture and save it in a DICOM dose RT file. The dose ocmputation can take some time. |
|SaveDoseBeamlets |   **true** =  save the dose of each beamlet in the reference frame of the low resolution CT (with aperture). The dose map can be loaded in a DICOM viewer and overlaid to the CT scan with original resolution. In addition, the test file *SpotTiming.txt* contains the timing of the delivery of each of the beamlets. |
|ComputeIMPTdose | **true** = compute the dose distribution for the standard IMPT plan (mother plan) with range shifter and range compensator. |
|CEFDoseGrid | OPTIONAL. e.g. [3, 3, 3] Pixel size (x,y,z in mm) of the dose map computed by MCsquare with the CEM. The size of the voxels in the geometry of the CEM is defined by the parameter *intrpCTpxlSize* which defines a high resolution geometry. However, the dose is accumulated in the larger voxels (of resolution *CEFDoseGrid*) in order to reduce the computation time. As the dose voxels are larger, the proton statistics increases more rapidly and it is possible to reduce the value of *protonsHighResDose* while keeping the statistical noise low in the dose voxels. If the parameter is commented out, MCsquare accumulate the dose on a grid with resolution *intrpCTpxlSize*.|
| fractions | Number of fractions for the treatment. The final spot weights vector will be divided by this number (w_per_fraction). For FLASH, this is the number of fraction PER beam; the total number of fractions is beam .* fractions as one beam is delivered per fraction |


Several parameters define the treatment machine properties.

| **Parameter** | **Description** |
| :----------- | :----------- |
|Inozzle |	Nozzle current (nA) during spot delivery. The charge in a spot is changed by controlling the delivery time. The current is the same for all the spots. If the requested current is higher than the maximum current of the machine, the nozzle current will be automatically reduced to the highest available current and a warning will be displayed in the console. Note that there is also a minimum delivery time for one PBS spot (specific for each machine type). If, for the specified current, the spot delivery time is smaller than the minimum time, then the spot delivery time will be forced to be equal to the minimum time (i.e. the current is reduced for that single PBS spot). |


NB: The field **MachineType** is not read from the YAML. The machine type is now defined in the BDL file. By defining one BDL file, one also define automatically the treatment machine type.

Several parameters define the statistics to be used in the Monte Carlo simulations.

| **Parameter** | **Description** |
| :----------- | :----------- |
|protonsBeamlet | Number of protons used by MCsquare in the computation of the dose influence matrix of each individual beamlets |
|protonsFullDose |Number of protons used by MCsquare in the computation of the dose in low resolution CT for the IMPT plan |
|protonsHighResDose | Number of protons used by MCsquare in the computation of the dose in high resolution CT with CEM|


Several parameters identify the RT struct to be used for the optimization.

| **Parameter** | **Description** |
| :----------- | :----------- |
|TargetROI | Name for target region of interest (ROI). This is typically the PTV.  |
|ExternalROI | Name for external ROI. This is the body contour.  |


# ‘Spike’ module defines the ConformalFLASH energy modulator

The properties of the material used to manufacture the CEM are defined in the ‘Spike’ module.

| **Parameter** | **Description** |
| :----------- | :----------- |  
|MinThickness |	Minimum thickness (mm) of the base plate of the ConformalFLASH Energy modulator |
|MaterialID |	ID of the material used for CEM as defined in MCsquare material list in the file *plugins/openMCsquare/lib/Materials/list.dat*|   
|SpikeType | Define the shape of the spike. **Up**: The shape is defined by *GridLayout* and the centre of the spike corresponds to the BP with shortest range. **Down** :  The shape is defined by *GridLayout* and the centre of the spike corresponds to the BP with longest range. **random** : randomize the position of the pixel columns . **smooth** : apply Gaussian filter to "smear" the spike edges. **ellipse** : The shape is an elliptical chimney. **fractal** : There are several square towers per PBS spots. The height of each tower is different. |
| SpikeOrientation | Direction of the spike of the CEM: **isocenter**, **source** |
|NbColumns | Used only for spikes of type 'fractal'. Number of towers (along one dimension) in one cell defining a PBS spot
|PreOptimization | Algorithm to pre optimize spike shape: uniform , Gaussian |
|Optimization | Objective function for the iterative optimization of spike shape: none , convolution |
| OptMaxIter | [OPTIONAL. If absent, the optimization finishes using the default MATLAB criteria] Optimization convergence criteria. This controls the max number iterations in finding the optimal spike dimension |
|intrpCTpxlSize | Size (mm) of the voxels of the high resolution interpolated CT and of the CEM in the interpolated CT scan. This also defines the resolution of the CEM exported in the RT ion plan. |
| Scattering | Scattering model used for CEM design. It relates the CEM material thickness to the spot sigma. Possible options are 'SAM', 'Moliere' and 'User'. If the value 'User' is selected, then the user must provide an implementation of the [user defined function](https://github.com/openFLASH/conformalFLASH/wiki/User_Scatter_Function).|

# The beam module

 This module defines the properties of each treatment beam. There is one set of parameter per treatment beam in the plan. If several beams are specified, place a '-' in front of the first field of each set of parameter (typically '- name'). All the other fields in the set should be aligned with the first letter of 'name'. If there is only one field, do not place the '-' symbol. All the other fields in the set should be aligned with the first letter of 'name'.

 Note that MIROPT uses the multi-field optimization (MFO). When several fields are defined, this can lead to highly non uniform dose distribution within each individual beam. When adding all the beams together, one then gets a uniform dose distribution. However, this is not ideal for a FLASH plan where one would deliver one beam per day. From day to day, it will be difficult to guarantee a good field patching and therefore this could result in a non uniform dose distribution.  Therefore, for FLASH, it is better use single field uniform dose (SFUD) optimization for each individual beam. In MIROPT, it is therefore better to define one YAML file per beam, with one single beam per YAML file.

| **Parameter** | **Description** |
| :----------- | :----------- |  
|name | Name of the treatment beam. This is DICOM tag (300A,00C2) BeamName in the RT ion plan. |
|GantryAngle |	Gantry angle in degrees|
|PatientSupportAngle |	Couch rotation angle in degree|
|isocenter| in mm, DICOM coordinates. You can set it manually, or leave empty. By default empty, it will be calculated as the center of the selected target |
|SpotAtIso|  [OPTIONAL: default = false]. If **true**, the spot lattice is centered so that there is a spot at isocenter |
|GridLayout |	Define the layout of the spots: HEXAGONAL (default) or SQUARE|
|LayerSpacing |	Spacing between energy layers in WET-mm (Water equivalent length). This defines the steps in the ConformalFLASH Energy modulator|
|SpotSpacing |	Lateral spacing between spots (in a plane orthogonal to beam direction) in mm. If SpotSpacing =0, then MIROPT finds the optimum spot spacing based on spot sigma at isocentre |
|NbScarves| The projection of the PTV into the beam's eye view is fitted with an ellipse. The spot scanning pattern is defined along long narrow stripes (called "scarves) which are paralell to the long axis of this ellipse. The number of scaves to align on top of the PTV projection is defined by *NbScarves*.|
|ApertureBlock |	1 = create an aperture block an include it in the CT scan so as to take it into account in the MCsquare simulations. The description of the aperture is also exported in the DICOM treatment plan.|
| AirGap | Air gap (mm) between skin and aperture block. If the field is missing, then the air gap is 0mm and the paerture touches the skin. |
|TargetMargin |	[x,y,z] in mm. The PTV is dilated in X,y,Z (DICOM CS) by the value defined in *TargetMargin* around the target. The PBS spots are positioned in the projection of this dilated volume.  The goal of expanding the PTV to place the spot is to take into account penumbra and position errors.|
|ApertureMargin | [x,y,z] in mm. The PTV is dilated in X,y,Z (DICOM CS) by the value defined in *ApertureMargin*. The contour of the aperture hole are defined by the projection of this dilated structure into the beam's eye view. |
|RangeModulatorID | Identifier for CEM. It will be saved in exported the DICOM plan in the tag (300A,0346) RangeModulatorID.

The parameter *ApertureMargin* can be used in order to control the placement of the PBS spots near the edges of the field. The figure below is a beam's eye view. The crosses represent the position of the center of the PBS spots. The red line is the aperture contour projected in the isocentre plane. The colored lines are the iso-contours of the WET to the distal surface of the PTV. For this specific example, the spot sigma is 14mm and the *SpotSpacing* is 21mm. As *SpotAtIso = true*, there is a PBS spot that is centered on the isocentre (X=0, Y=0).
On the right side of the fields, the center of the PBS spots are quite far from the aperture contour. For example, let's focus on the point at X=30mm, Y:0mm. This is just at the edge of the field. The dose delivered at this field edge comes from the penumbra of the spot delivered at X=20mm,Y=0mm. The center of the spots are too far from the edges of the aperture and therefore it is not the aperture that defines the lateral penumbra: it is the fall off of the spot at X=20mm,Y=0mm.

![Scanning time](https://github.com/openFLASH/conformalFLASH/wiki/images/spotLayout_margin5mm.png)  
*FIGURE : Beam's eye view. Units: mm. The crosses represent the center of the PBS spots. The red line represents the aperture contour in the isocentre plane. The colored lines are the iso-contours of the water equivalent thickness to the distal surface of the PTV. TargetMargin is 5mm.*

To improve the lateral penumbra, let's try to place a spot close to the aperture contour. If there were a spot at X=40,Y=0, this would give a more uniform dose close to the field edge because then the aperture would chop the dose, not the lateral penumbra of a PBS spot.
Let's try and place the center of a PBS spot in the aperture block. This can be controlled with the parameter *TargetMargin*.
*TargetMargin* defines the distance from the aperture hole at which MIROPT is still allowed to place a PBS spot. This parameter allows MIROPT to place the center of a PBS spot in the aperture block so that the fall off of the spot gets through the aperture opening while the center of the spot is blocked by the aperture. This is very much the philosophy of double scattering.

The figure below shows the spot placement in the case of a spot spacing of 21mm and *TargetMargin* 15mm. There are now spots placed inside the aperture block with a lateral fall off that leaks into the aperture hole. These spots will improve the lateral fall off on the edge of the field.

![Scanning time](https://github.com/openFLASH/conformalFLASH/wiki/images/spotLayout_margin15mm.png)  
*FIGURE : Beam's eye view. Units: mm. The crosses represent the center of the PBS spots. The red line represents the aperture contour in the isocentre plane. The colored lines are the iso-contours of the water equivalent thickness to the distal surface of the PTV. TargetMargin is 15mm.*

# Properties of the range shifter in the ‘RSinfo’

 The range shifter properties are defined in the ‘RSinfo’ module in each ‘Beams’ module. MIROPT will automatically define the water equivalent thickness of the range shifter to be used, based on the maximum energy of the beam and the range to the distal surface of the PTV and the WET of the base of the CEM.

| **Parameter** | **Description** |
| :----------- | :----------- |  
|RangeShifterID |	ID defined in the exported in tag (300A,0318) RangeShifterID of the DICOM treatment plan |

# Objective function in optFunction module

 This module defines the different terms of the objective function to minimize. There is one set of parameters per term in the objective function. If several terms are specified, place a '-' in front of the first field of each set of parameters (typically '- name'). All the other fields in the set should be aligned with the first letter of 'name'. If there is only one term, do not place the '-' symbol. All the other fields in the set should be aligned with the first letter of 'name'.

For each term of the objective function, the following parameters shall be defined:

| **Parameter** | **Description** |
| :----------- | :----------- |  
| name	| Type of objective function. In addition to the functions available in standard MIROPT, the new types available in the ConformalFLASH library are: **minDR** : The average of the percentile dose rate over all voxel meeting the ‘Dref’ constraint is computed. There is a penalty in the objective function if this average is smaller than ‘DRref’. **minDRm** : The median of the percentile dose rate over all voxels meeting the ‘Dref’ constraint is computed. There is a penalty in the objective function if this average is smaller than ‘DRref’. **minDADRm** : The median of the dose averaged dose rate over all voxel meeting the ‘Dref’ constraint is computed. There is a penalty in the objective function if this average is smaller than ‘DRref’.  |
| ROIname |	Name of the RT struct in which the constraint on the objective function is computed|
| intersect |	Name of the RT struct intersecting ‘ROIname’. The objective function is computed only for the voxels which are in the intersection  between structure ‘ROIname’ and structure ‘Intersect’. If ‘Intersect’ is defined, ‘Remainder’ must be empty.|
| remainder |	Name of the RT struct intersecting ‘ROIname’. The objective function is computed only for the voxels of ‘ROIname’ which are not in the intersection between structure ‘ROIname’ and structure ‘Intersect’. If ‘Remainder’ is defined, ‘Intersect’ must be empty.|
|Dref |	Dose (Gy) threshold. The constraint ‘Name’ is applied to the voxel that receive a dose larger than ‘Dref’.|
|DRref |	Reference dose rate (Gy/s). The objective ‘Name’ tries to reach a dose rate above ‘DRref’|
|Vref |	For for minDVH and maxDVH functions, defines the reference volume in which the reference dose 'Dref' should be reached. For minDR and minDRm, defines the dose percentile to include in the computation of the percentile dose rate. For example, *Vref=0.98* means that the dose rate is computed as the ratio of 98% of the dose by the time taken to deliver 98% of the dose. Vref is ignored for the other objective functions.|
|impw	| Weight given to this term of the objective function. The objective function is the weighted sum of all the terms. |
| robust	| For the ConformalFLASH library, this parameter should be set to 0.  1 = robustness optimization needs to be applied to this volume (only available for standard MIROPT), otherwise set to 0 (to be used for the ConformalFLASH library) 	|
