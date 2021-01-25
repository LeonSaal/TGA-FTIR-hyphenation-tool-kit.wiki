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



# Fits
To perform the `.fit` operation on several objects and calculate statistical values for samples of the same type, the `fits()` fuction is used.

the objs-list may contain different samples, as they are sorted internally according to following mask:
**sample_numbe**r where number has up to three digits. 
> E.g. calcium-oxalate-monohydrate_01 is recognized as calcium-oxalate-monohydrate with the number 01. 

For all samples in the _objs_ list, the mean and standard deviation (stddev) are calculated for the _center_, _height_, _hwhm_, _area_ and _mmol_ for each group (gaussian function). For the _mmol_per_mg_, _q_, the deviation, _Δq_ (dev), is calculated according to error propagation with Δn = LOD and Δm = mass resolution of thermo balance. For multiple measurements, the mean deviation is used. 
 
![image](https://user-images.githubusercontent.com/68274160/105711261-9a72ca00-5f18-11eb-9548-142dfe18dba1.png)
![image](https://user-images.githubusercontent.com/68274160/105711166-757e5700-5f18-11eb-89f4-b0f2c7165c85.png)

_Eq: deviation of molar amount_

![image](https://user-images.githubusercontent.com/68274160/105711205-85963680-5f18-11eb-8534-3beb7e2974ab.png)

_Eq: mean deviation_

# Robustness
To test the robustness of the fitting procedure by varying the fitting parameters center, center tolerance, initial height and HWHM as well as maximum HWHM, the `robustness()` funtion is used.

For each parameter, initial center (_center_0_), center tolerance (_tolerance_center_),  maximum HWHM (_hwhm_max_), initial height (_height_0_) and initial HWHM (_hwhm_0_) it was raised and lowered by the respective variance (_var_T_ for center and tolerance center and maximum HWHM and _var_rel_ for initial height and HWHM relative to maximum height and HWHM). For _center_, the initial center is varied separately for each gaussian function.

For each obj in objs, this results in 1 + 2 * (4 + N(gaussian functions)) individual fits.
> 1 [initial fit] + 2 [due to raising and lowering] * (4 [_tolerance_center_, _hwhm_max_, _height_0_, _hwhm_0_] + N(gaussian functions))

For each of the five parameters, there are now two results for _q_ in addition to the initial results, 11 in total. For a better overview these results are further summarized:

* mean: mean of all mean values for each sample
* meanstddev: standard deviation of all mean values for each sample
* stddev: standard deviation for all individual measurement of each sample
* min: minimum _q_ from all 11 fitting results
* max: maximum _q_ from all 11 fitting results