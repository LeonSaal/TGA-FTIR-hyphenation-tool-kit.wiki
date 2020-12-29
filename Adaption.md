The functions reading TG and IR-data are designed to work with the output of distinct devices, namely the _TGA/DSC 3+ thermobalance_ (Mettler Toledo) and _Nicolet iS50 FTIR-spectrometer_ (Thermo Scientic). **For other devices, the code has to be modified accordingly**. 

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
___

# profile=

### _For most cases it should suffice to change the parameters of the function pd.read_csv(). See the [Pandas documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)._