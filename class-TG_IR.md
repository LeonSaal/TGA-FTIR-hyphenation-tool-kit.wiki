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
## `corr(self,baseline,**kwargs)`

### Parameters
+ **baseline: str**.
+ **how: {'h2o','mass',None} or float**. default 'h2o'
+ **plot: boolean**. default False
+ **ref_mass: {'sample_mass','dry_mass','final_mass',None}**. default=None
## `.plot()`
### Parameters
+ 

## `.fit()`
### Parameters

## `.save()`
### Parameters

## `.calibrate()`
### Parameters