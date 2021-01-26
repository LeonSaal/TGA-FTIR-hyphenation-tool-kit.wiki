The functions reading TG and IR-data are designed to work with the output of distinct devices, namely the _TGA/DSC 3+ thermobalance_ (Mettler Toledo) and _Nicolet iS50 FTIR-spectrometer_ (Thermo Scientic). 
If the TG-data is structured similar to...

![tg Kopie](https://user-images.githubusercontent.com/68274160/105706643-14538500-5f12-11eb-9927-c2e8a4f2c2c8.png)

... you can add a row to _TGA_import_profiles.xlsx_. Make sure, that you just alter the order of column names but not the names itself. The 'sep' column is meant for the decimal separator. In the _settings.ini_ under [coupling] you can now specify the default profile name. 

**If that does not work, the code has to be modified accordingly**. 

The files to be modified are located as follows:
+ TGA_FTIR_tools
   + input_output
      + TGA.py
      + FTIR.py

# TGA.py 
`read_TGA()` has to be modified in such way, that it returns a [Pandas DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) with following columns in the given order:
+ 'time' in seconds
+ 'sample_temp' in °C
+ 'reference_temp' in °C
+ 'sample_mass' in mg

Optional:
+ 'heat_flow' in mW

`TGA_info()` can be modified in such way, that it returns a [dictionary](https://docs.python.org/3/tutorial/datastructures.html#dictionaries) with more information on the TGA e.g. used method, date...
This is not mandatory for proper functionality. Some features however may be compromised.
___
# FTIR.py
 `read_FTIR()` has to be modified in such way, that it returns a [Pandas DataFrame](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.DataFrame.html) with following columns in the given order:
+ 'time' in seconds
+ 'gas' for each gas in lower case characters e.g. 'co', 'co2'.