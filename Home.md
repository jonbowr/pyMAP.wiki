Welcome to the pyMAP wiki!

This will be our spot to access usage info about our data analysis and processing package.

## Install and Setup Guide

[pyMAP_start_guide.pdf](https://github.com/jonbowr/pyMAP/files/11180659/pyMAP_start_guide.pdf)

### Make sure to add anaconda to path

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


### Also add ipython defaults
- copy ipythondefaults from package to
users\USERNAME\.ipython\profile_default
- edit path spot to do the stuff

This wiki is currently in beta
