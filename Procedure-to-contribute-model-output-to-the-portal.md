## Set up a THREDDS Data Server 

* Find someone with a THREDDS Data Server or [install your own](http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/).  It should take your system admin about 1-2 hours. 
* Create an "all" catalog that includes a `datasetScan` aggregation that points to a top level folder under which will store your data files. See this [GIS Stackexchange answer](http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data)

## Add datasets to an existing THREDDS Data Server

* For each simulation that appears on the portal, you need: (1) some NetCDF files in a directory, and (2) an NcML file that starts with “00_dir” (e.g. “00_dir_roms.ncml”) to aggregate, standardize and describe the dataset.

* For ROMS datasets, you can use use the [yaml2roms](https://github.com/USGS-CMG/yaml2ncml) python script to generate the NcML, using a YAML text file as input.  Editing the YAML is simpler than editing the NcML directly because don't have to edit attributes for multiple variables.  You want the name of the resulting NcML file to start `00_dir` and end with `.ncml`, like `00_dir_roms.ncml`.  Here's an [example YAML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/yaml2ncml/tests/roms.yaml) and the [ROMS NcML file](https://github.com/USGS-CMG/yaml2ncml/blob/master/yaml2ncml/tests/test6.ncml) that should result.

* Add the catalog that your NcML file is in to the [list of thredds catalogs](https://github.com/USGS-CMG/usgs-cmg-portal/blob/master/catalog_harvest/get_ncml_daily_iso.py#L12-L15) harvested by the catalog database.  To do this, click the pen icon to edit, make your changes, and then click the button at the bottom of the page to submit a pull request.  Your data will appear after your modification to the catalog has been approved (your pull request has been accepted).  
