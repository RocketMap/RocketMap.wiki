General Usage: 

```
usage: runserver.py [-h] [-a AUTH_SERVICE] [-u USERNAME] [-p PASSWORD]
                    [-l LOCATION] [-st STEP_LIMIT] [-sd SCAN_DELAY] [-cd]
                    [-ld LOGIN_DELAY] [-dc] [-H HOST]
                    [-P PORT] [-L LOCALE] [-c] [-d] [-m] [-ns] [-os] [-fl] -k
                    GMAPS_KEY [-C] [-D DB] [-np] [-ng] [-nk]
                    [--db-type DB_TYPE] [--db-name DB_NAME]
                    [--db-user DB_USER] [--db-pass DB_PASS]
                    [--db-host DB_HOST] [-wh [WEBHOOKS [WEBHOOKS ...]]]
```

## Arguments

`-h` - shows help message.  

### Authentication
`-a AUTH_SERVICE` - Auth Services, either one for all accounts or one per account. ptc or google. Defaults all to ptc.  
`-u USERNAME` - Username (Email if using google) one per account.  
`-p PASSWORD` - Password one per account or one if all the accounts have the same password.  

### Location
`-l LOCATION` - Location, can be an address or coordinates.  
`-c` - Coordinates transformer for China.  
`-fl` - Toggles off the ability to move the location marker to a fixed position.  
`-k` GMAPS_KEY - Google Maps Javascript API Key.  

### Server
`-H HOST` - Set web server listening host.  
`-P PORT` - Set web server listening port.  
`-m` - Mock mode. Starts the web server but not the background thread.  
`-ns` - No-Server Mode. Starts the searcher but not the Webserver.  
`-os` - Server-Only Mode. Starts only the Webserver without the searcher.  
`-C` - Enable CORS on web server.  

### Search settings
`-st STEP_LIMIT` - Steps, the amount of 'steps' the scan will make.  
`-sd SCAN_DELAY` - Time delay between requests in scan threads. Default is now 10 seconds  
`-ld LOGIN_DELAY` - Time delay between each login attempt.  
`-np` - Disables Pokemon from the map (including parsing them into db).  
`-ng` - Disables Gyms from the map (including parsing them into db).  
`-nk` - Disables PokeStops from the map (including parsing them into db).  

### Database
`-D DB`  - Change the name of the database file, default is `pogom.db`.  
`--db-type` - Database type, if you want to put data in Mysql database  
`--db-name` - Name of the database to be used  
`--db-user` - Username for the database  
`--db-pass` - Password for the database  
`--db-host` - IP or hostname for the database  
`--db-port` - Port for the database, default is 3306  
`--db-max_connections` - Max connections for the database  
`-cd` - Empties the existing database.   

### Other
`-dc` - Display Found Pokemon in Console.  
`-L LOCALE` - Locale for Pokemon names: default en, check locale folder for more options.  
`-d` - Debug Mode.    
`-nsc` - Disables the front-end search switch.