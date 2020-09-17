# TG_IR
## TG_IR(name, alias = 'load')
Initializes object with either TG or IR data or both. All files to be read must be within a subdirectory of the path supplied in `settings.ini` under _dir_data_. The functions reading TG and IR-data are designed to work with the output of distinct devices, namely the TGA/DSC 3+ thermobalance (Mettler Toledo) and Nicolet iS50 FTIR-spectrometer (Thermo Scientic). For other devices, the code has to be modified accordingly. Further information can be found on the page on [Adaption](https://github.com/LeonSaal/TG_IR/wiki/Adaption).
## Parameters
+ **name: str**. Unique root name of measurement. 

Optional:
+ **alias: str**. Default 'load'. Alias for measurement to show in plots. If default, tries to read alias from `Samplelog.xlsx`, except is the supplied _name_.

___
# Class variables
Optional:
## Calibration data:
+ **TG_IR.linreg: pandas.DataFrame**. Contains characteristic values for the calibrated gases, such as 'slope' and 'intercept'.
+ **TG_IR.stats: pandas.DataFrame**. Contains statistical parameters regarding the linear regression, such as _LOD_ and _LOQ_.


___
# Instance variables
## TG_IR.info: dict 
Contains information on the sample as well as characteristic masses or total released gases.
### keywords
+ **name: str**. See initialization.
+ **alias: str**. See initialization.
+ **sample_mass: float**. Initial mass.
+ **reference_mass: str**. Mass used to normalize data e.g. 'sample_mass'.

## TG_IR.tga: pandas.DataFrame
Contains TG-data in tabular form. 
Columns:
+ t
+ Ts
+ mass

## TG_IR.ir: pandas.DataFrame
Contains IR-data in tabular form. 
Columns:
+ t
+ Ts
+ gases

___
# Methods
## `TG_IR.corr`
### TG_IR.corr(self, reference, **kwargs)
Corrects raw data with data from reference measurement. For more information visit the page on the [Correction of raw data](https://github.com/LeonSaal/TG_IR/wiki/Correction-of-raw-data). From the corrected data, the drying point is derived and the total amount of released gases is calculated. TG_IR.info is expanded by the keywords:
+

### Parameters
+ **reference: str**.  Unique root name of reference measurement. 

Optional:
+ **how: {'h2o', 'mass', float, None}**. default 'h2o'. Method to determine the dry point of the sample. If 'h2o', the dry point is derived from the water peak between 50 and 200 °C. Similar with 'mass', the dry point is derived from DTG. If a float is supplied, the value is interpreted as the dry temperature. If the sample is expected to be dry in the first place, None should be supplied.  
+ **plot: boolean**. default False. Show plots with data after and prior to correction as well as the determination of the dry point.
+ **ref_mass: {'sample_mass', 'dry_mass', 'final_mass', None}**. default None. Reference mass to calculated the relative mass steps. If None, TG_IR.info['reference_mass'] is used.

## `TG_IR.plot`
### TG_IR.plot(self, which, save = False, x_axis = 'Ts', y_axis = 'orig', ylim = [None,None], xlim = [None,None], legend = False, gases = [])
Different plotting options for TG, IR or combined data. 
### Parameters
+ **which: {'IR', 'DIR', 'cumsum', 'IR_to_DTG', 'TG', 'heat_flow'}**. Plot to show. 'IR' for IR data, 'DIR' for first derivative of IR data, 'cumsum' for cumulative IR data, 'TG' for TG data, 'heat_flow' for heat_flow data and 'IR_to_DTG' for comparison of DTG with DTG reconstructed from IR data.

Optional:
+ **save: boolean**. default False. Saving of Figure. Resolution can be modified in `settings.ini` in the section [plotting] under 'DPI'.
+** x_axis: {'Ts', 't'}**. Default 'Ts'. x-axis can be either sample temperature or measurement time.
+ **y_axis: {'orig', 'rel'}**. Default 'orig'. y-axis can be either original ('orig') data in units of raw data or relative ('rel') values normalized on the reference mass. If which = 'IR'
+ **ylim: array-like**. Default [None,None]
+ **xlim: array-like**. Default [None,None]
+ **legend: boolean**. Default True

Only if which in ['IR', 'DIR', 'cumsum', 'IR_to_DTG']
+ **gases: list**. Default []. Select subset of gases found in columns of TG_IR.ir.

## `TG_IR.fit`
### TG_IR.fit(self, reference, tol_c = 30, tol_hwhm = 95, T_max = None, plot = True, func = multi_gauss, y_axis = 'orig', save = True)
### Parameters
+ reference: str

Optional:
+ **tol_c: float**. Default 30
+ **tol_hwhm: float**. Default 95
+ **T_max: float or None**. Default None
+ **plot: boolean**. Default True
+ **func: callable**. Default fit.multi_gauss
+ **y_axis: {'orig', 'rel'}**. Default 'orig'
+ **save: boolean**. Default True

## `TG_IR.save`
### TG_IR.save(self, how = 'pickle', update_all = False, overwrite = False)
### Parameters
Optional:
+ **how: {'pickle', 'excel'}**. Default 'pickle'
+ **update_all: boolean**. Default False
+ **overwrite: boolean**. Default False

## `TG_IR.calibrate`
### TG_IR.calibrate(plot = False, mode = 'load', method = 'max')
### Parameters
+ **plot: boolean**. Default False
+ **mode: {'load', 'recalibrate'}**. Default 'load'
+ **method: {'max', 'co_oxi', 'mlr'}**. Default 'max'
