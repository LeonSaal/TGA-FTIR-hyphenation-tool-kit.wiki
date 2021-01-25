The release rates of gases can be deconvoluted in order to estimate the contribution of different entities. For samples of activated carbons e.g. this could be different oxygenated surface complexes, that decompose in overlapping temperature ranges, releasing the same gas(es).

![deconv_scheme - Kopie](https://user-images.githubusercontent.com/68274160/105710666-b7f36400-5f17-11eb-8a0a-949bf13e463a.png)


The deconvolution is performed using the [Scipy curve_fit](https://docs.scipy.org/doc/scipy/reference/generated/scipy.optimize.curve_fit.html) function and the _Trust Region Reflective algorithm_. By default the sum of gaussian functions is used to represent the gas profiles. 
Each gaussian function can be characterized with three parameters:
+ center (T_m) in °C, the mode of the function
+ height in arbitrary units, depending on FTIR. The maximum height at peak center
+ width in °C (commonly, the **H**alf **W**idth at **H**alf **M**aximum, **HWHM** is used)


![image](https://user-images.githubusercontent.com/68274160/105710221-1704a900-5f17-11eb-9eee-41b80178c22d.png)

# Initial values and bounds

Initial values and bounds for the optimization can be defined in the file _Fitting parameter.xlsx_.
For a proper functionality, solely the sheet with the name _'center_0'_ must be filled in.
In the first column, the name of the parameter sets are listed that can be used as _'reference'_ for the fitting functions of the package.

The first two rows specify the name and released gas of the different entities. More entities can be appended in new columns. In your _'reference'_ row, the initial position of the peaks can be defined. Only entities with supplied value are used for the deconvolution.

The other sheets of the file can be used to define individual initial values as well as upper and lower boundaries for center, HWHM and height for each entity. Blank cells are internally filled with the default values supplied in the __settings.ini__ file.

+ The initial values for HWHM and height are defined as a fraction of the upper bounds.
   > E.g. supplying _HWHM_0: 0.5_ and _HWHM_max: 95_ results in an initial value for HWHM of 0.5 * HWHM_max = 47.5.
+ Default for _height_max_ is 'max' which represents the maximum value of the relese rate.

+ The Boundaries for 'center' are set as an symmetric interval with the width 2 * tol_center around the initial values. 
   > E.g. supplying center_0 = 300, tol_center: 30 results in the interval [center_0 - tol_center, center_0 + tol_center] = [270, 330]

**For all manually supplied parameters, __min_ < __0_ < __max_ must hold!**