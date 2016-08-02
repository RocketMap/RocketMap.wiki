## Updated wiki page: https://www.jonaharagon.com/PoGoMapWiki/#!Usage.md

Please go to the new wiki for the most up-to-date information :)

General Usage: 

```
usage: runserver.py [-h] [-a AUTH_SERVICE] [-u USERNAME] [-p PASSWORD]
                    [-l LOCATION] [-st STEP_LIMIT] [-sd SCAN_DELAY] [-cd]
                    [-td THREAD_DELAY] [-ld LOGIN_DELAY] [-dc] [-H HOST]
                    [-P PORT] [-L LOCALE] [-c] [-d] [-m] [-ns] [-os] [-fl] -k
                    GMAPS_KEY [-C] [-D DB] [-t NUM_THREADS] [-np] [-ng] [-nk]
                    [--db-type DB_TYPE] [--db-name DB_NAME]
                    [--db-user DB_USER] [--db-pass DB_PASS]
                    [--db-host DB_HOST] [-wh [WEBHOOKS [WEBHOOKS ...]]]
```

## Arguments

`-h` - shows help message.  
`-se` - Reads config.ini (deprecated in new versions)

### Authentication
`-a AUTH_SERVICE` - Auth Service (ptc or google).  
`-u USERNAME` - Username (Email if using google).  
`-p PASSWORD` - Password.  

### Location
`-l LOCATION` - Location, can be an address or coordinates.  
`-c` - Coordinates transformer for China.  
`-fl` - Toggles the search bar, uses a 'fixed' location.  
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
`-sd SCAN_DELAY` - Time delay between requests in scan threads.  
`-td THREAD_DELAY` - Time delay between each scan thread loop.  
`-ld LOGIN_DELAY` - Time delay between each login attempt.  
`-np` - Disables Pokemon from the map (including parsing them into local db).  
`-ng` - Disables Gyms from the map (including parsing them into local db).  
`-nk` - Disables PokeStops from the map (including parsing them into local db).  

### Other
`-dc` - Display Found Pokemon in Console.  
`-L LOCALE` - Locale for Pokemon names: default en, check locale folder for more options.  
`-d` - Debug Mode.  
`-D DB`  - Change the name of the database file, default is `pogom.db`.  
`-t` - Number of threads, default is set to 1.      
`-cd` - Empties the existing database.      
`-nsc` - Disables the front-end search switch.