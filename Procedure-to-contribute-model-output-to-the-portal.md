## Set up a THREDDS Data Server 

* Find someone with a THREDDS Data Server or [install your own](http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/).  It should take your system admin about 1-2 hours. 
* Create an "all" catalog that includes a `datasetScan` aggregation that points to a top level folder under which will store your data files. See this [GIS Stackexchange answer](http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data)

## Add datasets to an existing THREDDS Data Server

* For each simulation, drop your simulation NetCDF files in a directory, and then just add an NcML file that starts with “00_dir” (e.g. “00_dir_roms.ncml”) to aggregate, standardize and describe the dataset: Here is a [sample ROMS NcML file](https://github.com/ESIPFed/cf-dataset-curator/blob/master/datasets/mvco_roms/00_dir_roms.ncml) 
* For ROMS datasets, you can use use the [yaml2roms](https://github.com/USGS-CMG/yaml2ncml) python script to generate the NcML, using a YAML text file as input.  Editing the YAML is simpler than editing the NcML directly because don't have to edit attributes for multiple variables.   
* If you want your data to end up in the portal, [add “CMG_Portal” to the “project” attribute](https://github.com/USGS-CMG/yaml2ncml/blob/master/yaml2ncml/tests/test6.ncml#L14) of your NcML, and add the catalog that your NcML file is in to the [list of thredds catalogs](https://github.com/USGS-CMG/usgs-cmg-portal/blob/master/catalog_harvest/get_ncml_daily_iso.py#L12-L15) harvested by the catalog database.  To do this, click the pen icon to edit, make your changes, and then submit a pull request.  Your data will appear after your modification to the catalog has been approved (your pull request has been accepted).  
