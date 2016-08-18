General Usage:

-----------

usage: runserver.py [-h] [-a AUTH_SERVICE] [-u USERNAME] [-p PASSWORD]
                    [-l LOCATION] [-st STEP_LIMIT] [-sd SCAN_DELAY]
                    [-ld LOGIN_DELAY] [-lr LOGIN_RETRIES] [-sr SCAN_RETRIES]
                    [-dc] [-H HOST] [-P PORT] [-L LOCALE] [-c] [-d] [-m] [-ns]
                    [-os] [-nsc] [-fl] -k GMAPS_KEY [--spawnpoints-only] [-C]
                    [-D DB] [-cd] [-np] [-ng] [-nk]
                    [-ss [SPAWNPOINT_SCANNING]] [--dump-spawnpoints]
                    [-pd PURGE_DATA] [-px PROXY] [--db-type DB_TYPE]
                    [--db-name DB_NAME] [--db-user DB_USER]
                    [--db-pass DB_PASS] [--db-host DB_HOST]
                    [--db-port DB_PORT]
                    [--db-max_connections DB_MAX_CONNECTIONS]
                    [-wh [WEBHOOKS [WEBHOOKS ...]]] [--webhook-updates-only]
                    [--ssl-certificate SSL_CERTIFICATE]
                    [--ssl-privatekey SSL_PRIVATEKEY]

Args that start with '--' (eg. -a) can also be set in a config file
(C:\Users\rapte\Downloads\pokemon go map\PokemonGo-
Map\pogom\../config/config.ini or ). The recognized syntax for setting (key,
value) pairs is based on the INI and YAML formats (e.g. key=value or
foo=TRUE). For full documentation of the differences from the standards please
refer to the ConfigArgParse documentation. If an arg is specified in more than
one place, then commandline values override config file values which override
defaults.

optional arguments:
  -h, --help            show this help message and exit
  -a AUTH_SERVICE, --auth-service AUTH_SERVICE
                        Auth Services, either one for all accounts or one per
                        account. ptc or google. Defaults all to ptc.
  -u USERNAME, --username USERNAME
                        Usernames, one per account.
  -p PASSWORD, --password PASSWORD
                        Passwords, either single one for all accounts or one
                        per account.
  -l LOCATION, --location LOCATION
                        Location, can be an address or coordinates
  -st STEP_LIMIT, --step-limit STEP_LIMIT
                        Steps
  -sd SCAN_DELAY, --scan-delay SCAN_DELAY
                        Time delay between requests in scan threads
  -ld LOGIN_DELAY, --login-delay LOGIN_DELAY
                        Time delay between each login attempt
  -lr LOGIN_RETRIES, --login-retries LOGIN_RETRIES
                        Number of logins attempts before refreshing a thread
  -sr SCAN_RETRIES, --scan-retries SCAN_RETRIES
                        Number of retries for a given scan cell
  -dc, --display-in-console
                        Display Found Pokemon in Console
  -H HOST, --host HOST  Set web server listening host
  -P PORT, --port PORT  Set web server listening port
  -L LOCALE, --locale LOCALE
                        Locale for Pokemon names (default: en, check
                        static/dist/locales for more)
  -c, --china           Coordinates transformer for China
  -d, --debug           Debug Mode
  -m, --mock            Mock mode. Starts the web server but not the
                        background thread.
  -ns, --no-server      No-Server Mode. Starts the searcher but not the
                        Webserver.
  -os, --only-server    Server-Only Mode. Starts only the Webserver without
                        the searcher.
  -nsc, --no-search-control
                        Disables search control
  -fl, --fixed-location
                        Hides the search bar for use in shared maps.
  -k GMAPS_KEY, --gmaps-key GMAPS_KEY
                        Google Maps Javascript API Key
  --spawnpoints-only    Only scan locations with spawnpoints in them.
  -C, --cors            Enable CORS on web server
  -D DB, --db DB        Database filename
  -cd, --clear-db       Deletes the existing database before starting the
                        Webserver.
  -np, --no-pokemon     Disables Pokemon from the map (including parsing them
                        into local db)
  -ng, --no-gyms        Disables Gyms from the map (including parsing them
                        into local db)
  -nk, --no-pokestops   Disables PokeStops from the map (including parsing
                        them into local db)
  -ss [SPAWNPOINT_SCANNING], --spawnpoint-scanning [SPAWNPOINT_SCANNING]
                        Use spawnpoint scanning (instead of hex grid)
  --dump-spawnpoints    dump the spawnpoints from the db to json (only for use
                        with -ss)
  -pd PURGE_DATA, --purge-data PURGE_DATA
                        Clear pokemon from database this many hours after they
                        disappear (0 to disable)
  -px PROXY, --proxy PROXY
                        Proxy url (e.g. socks5://127.0.0.1:9050)
  --db-type DB_TYPE     Type of database to be used (default: sqlite)
  --db-name DB_NAME     Name of the database to be used
  --db-user DB_USER     Username for the database
  --db-pass DB_PASS     Password for the database
  --db-host DB_HOST     IP or hostname for the database
  --db-port DB_PORT     Port for the database
  --db-max_connections DB_MAX_CONNECTIONS
                        Max connections (per thread) for the database
  -wh [WEBHOOKS [WEBHOOKS ...]], --webhook [WEBHOOKS [WEBHOOKS ...]]
                        Define URL(s) to POST webhook information to
  --webhook-updates-only
                        Only send updates (pok├⌐mon & lured pok├⌐stops)
  --ssl-certificate SSL_CERTIFICATE
                        Path to SSL certificate file
  --ssl-privatekey SSL_PRIVATEKEY
                        Path to SSL private key file