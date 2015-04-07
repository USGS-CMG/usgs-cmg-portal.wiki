**collect.py** is a program to read EPIC format netcdf(3) files [grouped by the experiment in which they were collected] and convert them to CF-1.6 compliant (discrete samples) netcdf(4) files.  These output CF-1.6 files will be incorporated into the portal, and be harvested into the IOOS database.

Collect.py must have a file that provides experiment-level metadata.  The default name of this file is project_metadata.csv, and it should be in the same location as collect.py.  The columns must contain:
1- Experiment Name [project_name]- string must match the directory name where the data files are (case sensitive)
2- Scientist Name [contributor_name] - Name of the PI conducting the research
3- Title [project_title] - longer version of the Experiment Name
4- abstract [project_summary] - experiment summary: what was collected and why?
5- default server location [catalog_xml] - where to download the data from
A different file name may be specified using the -c option

If you don't specify any projects with the -p option, it will try to do all the experiments it finds in the .csv file.  To see the help for collect.py enter:
```
 python collect.py -h
```
This command works, since --download is required.  The last column of the project_metadata.csv has the URL to the data for the experiment directory in column 1.
```
python collect.py --projects MAMALA_BAY --download --output=../../CF-1.6/
``` 
This command does not work, presumably because of not having the download: $ python collect.py --projects MAMALA_BAY --output=../../CF-1.6/
