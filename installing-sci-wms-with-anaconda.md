
```
conda create -n sci-wms python=3.4
source activate sci-wms
cd /home/usgs/python
git clone https://github.com/sci-wms/sci-wms.git
cd sci-wms
conda install anaconda-client
conda install --file requirements.txt
conda install --file requirements-prod.txt
conda install --file requirements-test.txt
# downgrade libspatialindex from 1.8.5 to 1.8.0
conda install --channel rustychris libspatialindex==1.8.0
export DJANGO_SETTINGS_MODULE="sciwms.settings.prod"
python manage.py migrate
python manage.py createsuperuser
py.test -rxs --verbose
```


