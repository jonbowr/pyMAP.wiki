#  Data Pipeline

![image](https://user-images.githubusercontent.com/25371003/230655767-bd4463f8-5134-426b-b82e-2c4fff5aa6a3.png)

Green: Cloud version management and backup   
Blue: GIT version management   
Red: Not yet implemented   

- Sharepoint repo allows for easy collaboration with other institutions and minimal workload for operators
- Easy to access, raw data upload as easy as drag and drop
- Data and test documentation in sharepoint test repo automatically downloaded and versioned to filesystem on jill
- Simple ingestion of raw test data to SQL database by targeting a folder location within Test archive
- Pymap data ingestion functionality currently only implemented for IMAPlo EM data
- Planning on integrating supplemental data sets, IBEX-lo Flight and calibration data, Facility data

# IMAPlo Calibration Data Analysis
Sample Standardized routines:
- Direct event conversion: Time-of-Signal to Time-of-Flight
- Delay line removal, electron flight removal, electronics delay removal
- Direct event cleaning
    - Singles/Doubles/Triples, Checksum filter, speed filter (e.g. v(TOF1)<v(TOF2)), Quadrant selector  
- ToF efficiency determination
    - Overall detector efficiency From signal rates. 
    - Species dependent efficiency from direct events
- MCP gain 
- Measure and verify MCP bias voltage in optimal range
- Species-ToF determination and mass resolution
- Foil-energy loss estimation
- ToF-Model comparison for a given species/pac Voltage
- Direct event and instrument status quick plotting 


** need to add function calls giving user how do do this stuff

# Load Library
- load functions are organized according to instrument/facility, data type, and version
   - for a given instrument, IMAP-lo EM for example, we will want to process data of several different types (ILO_IFB, ILO_TOF_BD...). 
   - Given that the isntrument is in development, these functions may need to change with instrument modifications, requiring us to have different versions of load functions.  
- so we setup a library of functions all accessable to the .load command.

## Adding load functions
In the event that you want to add some new instrument data to the load library:
1. initialize a new folder by copying BLANK_LOAD_LIB and assigning it a name. Each instrument will need a load.py library. This load.py library must contain a load function which takes as input:
- as_runloc: Str file location pointing to the data we want to load 
- dtype: the data type (for a given instrument) we want to load
- version: Data Version
2. Add the folder location to the data/instrument/__init__.py
3. add a name for the load lib to the loadlib dictionary in data/load.py

** should really simplifiy this