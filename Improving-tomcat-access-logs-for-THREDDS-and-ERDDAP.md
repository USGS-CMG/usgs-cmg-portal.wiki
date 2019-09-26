The default tomcat access logging is pretty limited and does not include user agents. You can change this by updating the <Valve> lines in server.xml to be:
```
        <Valve className="org.apache.catalina.valves.AccessLogValve" directory="logs"
               prefix="localhost_access_log" suffix=".txt"
               pattern="combined" />
```
The important part is `pattern="combined"`. This enables user agent logging. The remote IP address logging doesn't seem to work, even after adding
```
        <Valve className="org.apache.catalina.valves.RemoteIpValve" />
```
above the access log valve. [More info on access logging here](https://tomcat.apache.org/tomcat-8.0-doc/config/valve.html#Access_Logging).