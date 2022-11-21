The default function predicting the spot $`\sigma`$ at the exit of a defined thickness of CEM is based on the Moliere theory. However, the researchers can provide their own function to described this scattering process. The parameter [Scattering](https://github.com/openFLASH/conformalFLASH/wiki/plan#spike-module-defines-the-conformalflash-energy-modulator) is set to *User*, then the algorithm will call a user defined function to compute the lateral scattering in the CEM.

The default scattering function computes the characteristic multiple angle scattering angle (in radian) at the top of different thicknesses of material (see [Figure 1](#Figure-1)). The scattering function is iteratively called by the CEM optimizer.

<a name="Figure-1"></a>
![Theta vs thickness](https://github.com/openFLASH/conformalFLASH/wiki/images/theta_vs_thickness.png)  
*FIGURE 1: Characteristic multiple angle scattering angle (radian) at the top of a step of height defined by the abscissa as computed by the Moliere theory for Tusk material and a 226MeV proton beam.*

This function is a standard Matlab.m function that is called by the CEM optimizer:

```
[theta_scattering] = getUserScatteringAngle(CEM_thickness, material)
```

The CEM optimizer will iteratively call the `getUserScatteringAngle` during the optimization of the CEM shape. The optimizer will provide the following inputs to the function:
 * **CEM_thickness** :  *SCALAR VECTOR*  where CEM_thickness(i) is the thickness (mm) of one of the CEM step
 * **material** : *STRING* wit the description of the material. This is the text string defined in the parameter *MaterialID* of the YAML.

 The function shall return a vector **theta_scattering**, with the same length as **CEM_thickness**. *theta_scattering(i)* is the characteristic multiple angle scattering angle (in radian) at the top of the step of height *CEM_thickness(i)*.

 An example of implementation of `getUserScatteringAngle` is available in the git.
