# Arcgis desktop

## Related Issues
[#93](https://github.com/gtkfi/ArcSDM/issues/93)
## Won't work even after installing scikit-learn
Check syntax on experimental toolbox still shows something like this after you have installed scikit-learn:
> ImportError: cannot import name __check_build__

**Fix** Additionally you might need to install scipy:
`python -m pip install -I scipy`

# ArcGis pro 
## Experimental tools require Scikit-learn and it won't install

* First make sure you have administrative privileges on your computer, if not, contact IT support for the rest of the steps
* Open ArcGis python command prompt under Arcgis category on your computers start menu
  * type `conda install scikit-learn` and press enter

Succesful isntalltion should look like this:
succesful_conda_install


Problem: Installation fails on conda
[[images/failed_scikit_install.png|alt=Install fails]]

**Solution**: You need to enable administrative python command prompt.  



To enable administrative python command prompt, right click python command prompt on your start menu and select 'more -> open file location`

[[images/pythonfix_open_fileloc.png|alt=pythonfix_open_fileloc]]


[[images/openfileproperties.png|alt=openfileproperties]]


Select advanced properties and enable "Run as administrator"
[[images/makefilerunasadmin.png|alt=makefilerunasadmin]]


And finally confirm change
[[images/finishchangingfile_runasadmin.png|alt=finishchangingfile_runasadmin]]

Now when opening ArcGis python command prompt from the shortcut, it should look like this:
Your administrative python command prompt window should look like this:
[[images/running_python_cmd_as_admin.png|alt=running_python_cmd_as_admin]]
