
# How to start

Either download the zip or to stay up to date with updates, get github desktop client from here:
https://desktop.github.com/


### Toolbox <br>
Click "Clone or download" and select suitable download option for you. "Download Zip" is the safe and easy choice, just open the zip anywhere you like and add the toolbox to ArcGis (Desktop or Pro). <br>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=w-EAv2A2jOM
" target="_blank"><img src="http://img.youtube.com/vi/w-EAv2A2jOM/0.jpg" 
alt="How to download and extract the toolbox" width="240" height="180" border="10" /></a>

#### Experimental toolbox

Experimental toolbox can't be made work in ArcGis desktop due to numpy version requirement mismatch of ArcGis and sklearn package used inside toolbox. After installing scikit-learn you will get ImportError: "cannot import name __check_build" error.



Experimental toolbox requires additional scipy tools. To install for ArcGis 10.7.1:
1. Start Windows command prompt and change your directory to your Arcgis desktop python installation (containing python.exe). Typically something like c:\python27xx\arcgis10.x\
1. For python 2.7.1x (AG 10.4-10.5(10.6?)), in commandprompt type
**python -m pip install -I scikit-learn**
1. Restart ArcMap

##### Solving installation problems on additional libraries
Refer to this [[guide for solving installation problems|Solving installation problems]]


##### ArcGis pro 2.5+ and experimental tools toolbox

New arcGis pro version includes Scipy and all you need to do is install scikit-learn from the package list.
However you can't always modify your default environment and you need to clone it from manage envronments button.
* Clone your environment and activate it from the python menu
* Restart Arcgis pro
* Go to Project - Python and press Add Packages. Select scikit-learn package and press install.

##### ArcGis pro 2.5 alternative installation method by python command line

First- 
* Close out of ArcGIS Pro
* Navigate to the Start Menu > All Programs >  ArcGIS > ArcGIS Pro > Python Command Prompt 
* Note that your prompt should look something like '(arcgispro-py3) C:\Users\tronkko\AppData\Local\ESRI\conda\envs\arcgispro-py3>'
* Once the command prompt opens up, type in conda create --name my_new_pro_env python=3.6



* Once the new variable is created, activate it by typing in activate my_new_pro_env
* Once activated, install the arcgis package by typing in conda install -c esri arcgis
* Once this is done installing, close out of the command prompt and open ArcGIS Pro again
* Navigate to Project > Python > change project environment drop-down to my_new_pro_env
* Select Add Package > find scikit-learn and it should be at version .19.0 or higher
* Add package 

[[images/conda_scikit-learn.png|alt=conda_scikit-learn.png]]


### Environmental values
Details here [[Environment-values|Environment-values]]




### Demodata <br>
Download the demodata as a zip package from here: https://www.dropbox.com/s/aq1ltwj2xldwkgs/ArcSDM%20Demodata.zip?dl=0  <br>
Open and save the zip optionally to your ArcSDM toolbox installation folder as "Data" folder. Then click "initworkdir.bat" to create (or overwrite older) working copy. <br>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=4rU1oDqEUrQ
" target="_blank"><img src="http://img.youtube.com/vi/4rU1oDqEUrQ/0.jpg" 
alt="How to download and extract the toolbox" width="240" height="180" border="10" /></a>


### Status
<br>
Status of the toolbox should be updated to wiki [Toolbox-details] <bR>


## Init new workdirectory

Do not work against data directory, instead make new work copy by clicking initworkdir.bat script:

[[images/initworkdir.png|alt=Initworkdir.png]]


