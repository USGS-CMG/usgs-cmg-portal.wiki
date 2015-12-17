## Set up a THREDDS Data Server 

* Find someone with a THREDDS Data Server or [install your own](http://www.unidata.ucar.edu/software/thredds/current/tds/tutorial/).  It should take your system admin about 1-2 hours. 
* Create an "all" catalog that includes a `datasetScan` aggregation that points to a top level folder under which will store your data files. See this [GIS Stackexchange answer](http://gis.stackexchange.com/questions/70919/setting-up-thredds-catalogs-for-ocean-model-data)