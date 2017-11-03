
# How to start

Either download the zip or to stay up to date with updates, get github desktop client from here:
https://desktop.github.com/


### Toolbox <br>
Click "Clone or download" and select suitable download option for you. "Download Zip" is the safe and easy choice, just open the zip anywhere you like and add the toolbox to ArcGis (Desktop or Pro). <br>

<a href="http://www.youtube.com/watch?feature=player_embedded&v=w-EAv2A2jOM
" target="_blank"><img src="http://img.youtube.com/vi/w-EAv2A2jOM/0.jpg" 
alt="How to download and extract the toolbox" width="240" height="180" border="10" /></a>

#### Experimental toolbox
Experimental toolbox requires additional scipy tools. To install for ArcGis 10.4.1:
1. Download and install python MS VC9 redistributable 
http://aka.ms/vcpython27
1. For python 2.7.10 (AG 10.4.1), in commandprompt type
**python -m pip install -I scikit-learn**
1. Restart ArcMap

##### ArcGis pro and experimental tools toolbox
Add scikit-learn library from integrated library manager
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


