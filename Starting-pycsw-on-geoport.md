restart the service:
```
sudo supervisorctl  restart pycsw
```
check that it's running:
```
http://geoport.whoi.edu/csw?service=CSW&version=2.0.2&request=GetCapabilities
```
