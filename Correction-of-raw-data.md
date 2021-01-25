## TG correction
For TG, a buoyancy blank value from an empty crucible is subtracted:

![TG_corr](https://user-images.githubusercontent.com/68274160/105708732-22ef6b80-5f15-11eb-81bb-276d64a29023.png)

_Fig.: Baseline correction for the thermal decomposition of Calciumoxalate monohydrate_

## IR correction
For IR, the signal is shifted in y direction so that the cumulated noise in phases of no release is constant.

### Before:
![cumsum_before](https://user-images.githubusercontent.com/68274160/105708793-34d10e80-5f15-11eb-9d8e-e952aa0c2f8e.png)

_Fig.: Cumulative IR-signal for the thermal decomposition of Calciumoxalate monohydrate, prior to correction_

### After:
![cumsum_after](https://user-images.githubusercontent.com/68274160/105708798-36023b80-5f15-11eb-901a-c5c63c80f51d.png)

_Fig.: Cumulative IR-signal for the thermal decomposition of Calciumoxalate monohydrate, after correction_

In the special case of CO2, the signal fluctuates periodically. Therefore, the baseline is aligned with the measurement and then subtracted from it: 

![CO2_corr](https://user-images.githubusercontent.com/68274160/105709574-318a5280-5f16-11eb-9989-e4554ab211d6.png)

_Fig.: CO2 correction for the thermal decomposition of Calciumoxalate monohydrate_