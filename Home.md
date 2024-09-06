Welcome to the pyMAP wiki!

This will be our spot to access usage info about our data analysis and processing package.

## Install and Setup Guide

[pyMAP_start_guide.pdf](https://github.com/jonbowr/pyMAP/files/11180659/pyMAP_start_guide.pdf)

#### Make sure to add anaconda to path 

- From start menu open Anaconda Prompt and run these commands where conda and where python, and you will get the following results,   

![image](https://user-images.githubusercontent.com/25371003/230676984-1f58008e-8974-4199-ac42-28946a6acc1c.png)

- Now, we have to add these two addresses to environment variables
- Copy the first path (conda path) from Anaconda Prompt that is C:\Users\RUMI\anaconda3\Scripts
- Open environment variables by typing env in the start menu
- Under the Advanced tab click on the Environment Variables button
- Under the User variables select Path and click on Edit
- Click on the New button and paste that copied path (conda path) in the field and click outside the edit field or press Enter
- Copy the second path (python path) from Anaconda Prompt that is C:\Users\RUMI\anaconda3
- Click on the New button and paste that copied path (python path) in the field and click outside the edit field or press Enter
- Click OK for every window
- Now open CMD and type conda --version and python --version one by one confirm if you have added the path to the environment variable correctly


**Also add ipython defaults
- copy ipythondefaults from package to
users\USERNAME\.ipython\profile_default
- edit path spot to do the stuff

This wiki is currently in beta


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