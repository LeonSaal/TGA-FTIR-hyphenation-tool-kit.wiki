The functions reading TG and IR-data are designed to work with the output of distinct devices, namely the TGA/DSC 3+ thermobalance (Mettler Toledo) and Nicolet iS50 FTIR-spectrometer (Thermo Scientic). For other devices, the code has to be modified accordingly. 
These functions are located as follows:
+ TGA_FTIR_tools
   + input_output
      + TGA.py
      + FTIR.py

The functions read_TGA() in TGA.py  has to be modified in such way, that it returns a pandas DataFrame with following columns in the given order:
+ 'time' in seconds
+ 'sample_temp' in °C
+ 'reference_temp' in °C
+ 'sample_mass' in mg

Optional:
+ 'heat_flow' in mW

The functions read_FTIR() in FTIR.py  has to be modified in such way, that it returns a pd.DataFrame with following columns in the given order:
+ 'time' in seconds
+ 'gas' for each gas in lower case characters

_For most cases it should suffice to change the parameters of the function pd.read_csv(). See the [Pandas documentation](https://pandas.pydata.org/pandas-docs/stable/reference/api/pandas.read_csv.html)._