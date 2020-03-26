## Time series processing on CHS Pangeo using Python

1. Sign up for Pangeo.  Get on the TIC, and fill out the [Pangeo Service Request Form](https://taskmgr.chs.usgs.gov/servicedesk/customer/portal/10/create/251).  Wait for it to be approved.  For more info on the process, see the [CHS Pangeo Support Page](https://support.chs.usgs.gov/display/CHSKB/Pangeo+Framework).

2. Login to http://pangeo.chs.usgs.gov, which will ask you which environment you want to run.  Choose the "default environment", which already contains stglib, xarray, pandas, hvplot, and lots of other useful libraries.  It will take a few minutes to spin up if you haven't used it for more than a few hours. 

3. Once you are logged in, by default you get the standard Jupyter notebook interface.  If you want to switch to the JupyterLab interface, edit the URL, replacing the trailing "tree" with "lab".  

   Example Jupyter Notebook interface: http://pangeo.chs.usgs.gov/user/rsignell@usgs.gov/tree 

   Example Jupyterlab interface: http://pangeo.chs.usgs.gov/user/rsignell@usgs.gov/lab

4. Your environment.  You can open a terminal in either Jupyter interface and examine your environment.  Anything in /home/jovyan will be persisted, and for small data, you can either use git or direct upload to bring code and small datasets into this environment.  Some repos that work with the CHS Pangeo default environment are at: https://code.chs.usgs.gov/earthmap/notebooks, including the [Pangeo Tutorial](https://code.chs.usgs.gov/earthmap/notebooks/pangeo-tutorial).  Feel free to clone them to your directory. 

5. Storing data in cloud object storage (S3).  For accessing larger data, and data that you want others to have access to, you want to upload data to cloud object storage (S3).   CHS has a bucket with read/write access for Pangeo users at: s3://pangeo-s3-demo-bucket. So for example, this code works in Pangeo:
   ```
   import fsspec
   import xarray as xr
   ncfile = fsspec.open('s3://pangeo-s3-demo-bucket/rsignell/testing/2651-A.cdf')
   ds_bucket = xr.open_dataset(ncfile.open())
   ```
   You can move data to the Pangeo bucket using the AWS console.  Go at http://awsconsole.chs.usgs.gov, select the radio button that says "adfs-pangeo-s3-demo", then go to the [pangeo-s3-demo-bucket](https://s3.console.aws.amazon.com/s3/buckets/pangeo-s3-demo-bucket/?region=us-west-2).   You can create folders or drag and drop data using the GUI.

   You can also move data from the command line using the AWS command line interface (CLI).  