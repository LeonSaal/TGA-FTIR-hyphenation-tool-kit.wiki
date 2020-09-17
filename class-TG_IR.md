# Initilization
## Arguments
+ name: root name for measurement  

## Parameters
+ **alias: str, default='load'**. Alias for measurement to show in plots. If default, tries to read alias from `Samplelog.xlsx`, except is the supplied _name_.

___
# Class variables
## `.linreg`
## `.stats`

___
# Instance variables
## `.info`
## `.tga`
## `.ir`

___
# Methods
## `TG_IR.corr`
### `TG_IR.corr(self, baseline, **kwargs)`

### Parameters
+ **baseline: str**.
+ **how: {'h2o', 'mass', None} or float**. default 'h2o'
+ **plot: boolean**. default False
+ **ref_mass: {'sample_mass','dry_mass','final_mass',None}**. default=None
## `.plot()`
### Parameters
+ **which: {'IR', 'DIR', 'cumsum', 'IR_to_DTG', 'TG', 'heat_flow'}**

optional:
+ **save: boolean**. default False
+** x_axis: {'Ts', 't'}**. Default 'Ts'
+ **y_axis: {'orig', 'rel'}**. Default 'orig'
+ **ylim: array-like**. Default [None,None]
+ **xlim: array-like**. Default [None,None]
+ **legend: boolean**. Default True

only for which in ['IR', 'DIR', 'cumsum', 'IR_to_DTG']
+ **gases: list**. Default []

## `.fit()`
### Parameters
+ reference: str

optional:
+ **tol_c: float**. Default 30
+ **tol_hwhm: float**. Default 95
+ **T_max: float or None**. Default None
+ **plot: boolean**. Default True
+ **func: callable**. Default fit.multi_gauss
+ **y_axis: {'orig', 'rel'}**. Default 'orig'
+ **save: boolean**. Default True

## `.save()`
### Parameters
optional:
+ **how: {'obj', 'excel'}**. Default 'obj'
+ **update_all: boolean**. Default False
+ **overwrite: boolean**. Default False

## `.calibrate()`
### Parameters
+ **plot: boolean**. Default False
+ **mode: {'load', 'recalibrate'}**. Default 'load'
+ **method: {'max', 'co_oxi', 'mlr'}**. Default 'max'
