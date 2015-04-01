## Introduction
The USGS Woods Hole Coastal and Marine Science Center is working with the USGS Center for Integrated Data and Analytics (CIDA) and Axiom Data Science to create a distributed yet integrated [Model and Time Series Portal].
(http://www.axiomdatascience.com/maps/cmg/#module-search?p=proj3857&b=google_hybrid&q=&tagId=&page=)

## How to get your data connected
* Find someone with a THREDDS Data Server or [install your own](http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/).  It should take your system admin about 1-2 hours. 
* Create an "all" catalog that includes a `datasetScan` aggregation that points to a top level folder under which will store your data files. See this [GIS Stackexchange answer](http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data)
* For each simulation, drop your simulation files in a directory, and then just add an NcML file that starts with “00_dir” (e.g. “00_dir_roms.ncml”) to aggregate, standardize and describe the dataset: Here is a [sample ROMS NcML file](https://github.com/ESIPFed/cf-dataset-curator/blob/master/datasets/mvco_roms/00_dir_roms.ncml) 
* If you want your data to end up in the portal, add “CMG_Portal” to the “project” attribute: 
`<attribute name=“project” value=“CMG_Portal”/>`. See example [here](https://github.com/ESIPFed/cf-dataset-curator/blob/8879ee52ac520300c818abfcd239fc43d487dd3c/datasets/mvco_roms/00_dir_roms.ncml#L27)
* If you want your datasets in a particular directory to be discoverable, edit the [list of thredds catalogs being harvested into the database](https://github.com/axiom-data-science/usgs-cmg-portal/blob/master/catalog_harvest/get_ncml_daily_iso.py#L22-L23), including the name and the URL of that directory catalog.  When you finish editing, submit the pull request.  Your data will appear after your modification to the catalog has been approved (your pull request has been accepted).  

