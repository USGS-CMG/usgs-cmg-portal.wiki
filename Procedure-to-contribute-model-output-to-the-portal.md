## Set up a THREDDS Data Server 

* Find someone with a THREDDS Data Server or [install your own](http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/).  It should take your system admin about 1-2 hours. 
* Create an "all" catalog that includes a `datasetScan` aggregation that points to a top level folder under which will store your data files. See this [GIS Stackexchange answer](http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data)

## Add datasets to an existing THREDDS Data Server

* For each simulation, drop your simulation NetCDF files in a directory, and then just add an NcML file that starts with “00_dir” (e.g. “00_dir_roms.ncml”) to aggregate, standardize and describe the dataset: Here is a [sample ROMS NcML file](https://github.com/ESIPFed/cf-dataset-curator/blob/master/datasets/mvco_roms/00_dir_roms.ncml) 
* For ROMS datasets, you can use a script to generate the NcML, using a YAML text file as input.  Why would you use a script to create a text file from another text file?  Because if you don't use a script you have to edit the attributes for each data to be SGRID compliant, specifying where the variable is on the staggered mesh.
* If you want your data to end up in the portal, add “CMG_Portal” to the “project” attribute: 
`<attribute name=“project” value=“CMG_Portal”/>`. See example [here](https://github.com/ESIPFed/cf-dataset-curator/blob/8879ee52ac520300c818abfcd239fc43d487dd3c/datasets/mvco_roms/00_dir_roms.ncml#L27)
* If you want your datasets in a particular directory to be discoverable, edit the [list of thredds catalogs being harvested into the database](https://github.com/USGS-CMG/usgs-cmg-portal/blob/master/catalog_harvest/get_ncml_daily_iso.py#L22-L23), including the name and the URL of that directory catalog.  When you finish editing, submit the pull request.  Your data will appear after your modification to the catalog has been approved (your pull request has been accepted).  
