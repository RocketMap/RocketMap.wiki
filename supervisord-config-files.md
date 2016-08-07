# PENDING UPDATE FOR NEW FILES IN CONTRIB/SUPERVISORD. 

# Assuming:

* You are running on Linux
* You have installed [supervisord](http://supervisord.org/)
* You have seen a shell prompt at least a few times in your life
* You have configured your stuff properly in `config.ini`
* You understand worker separation
* You can tie your own shoelaces

# The good stuff

Create directory `~/supervisor`, and `~/supervisor/procs.d`

Create file `~/supervisor/supervisord.conf`:

	[unix_http_server]
	file=/tmp/supervisor.sock   ; (the path to the socket file)
	;chmod=0700                 ; socket file mode (default 0700)
	;chown=nobody:nogroup       ; socket file uid:gid owner
	;username=user              ; (default is no username (open server))
	;password=123               ; (default is no password (open server))

	;[inet_http_server]         ; inet (TCP) server disabled by default
	;port=127.0.0.1:9001		; (ip_address:port specifier, *:port for all iface)
	;username=user              ; (default is no username (open server))
	;password=123               ; (default is no password (open server))

	[supervisord]
	logfile=/tmp/supervisord.log ; (main log file;default $CWD/supervisord.log)
	logfile_maxbytes=50MB        ; (max main logfile bytes b4 rotation;default 50MB)
	logfile_backups=10           ; (num of main logfile rotation backups;default 10)
	loglevel=info                ; (log level;default info; others: debug,warn,trace)
	pidfile=/tmp/supervisord.pid ; (supervisord pidfile;default supervisord.pid)
	nodaemon=false               ; (start in foreground if true;default false)
	minfds=1024                  ; (min. avail startup file descriptors;default 1024)
	minprocs=200                 ; (min. avail process descriptors;default 200)
	;umask=022                   ; (process file creation umask;default 022)
	user=root                    ; (default is current user, required if root)
	;identifier=supervisor       ; (supervisord identifier, default is 'supervisor')
	directory=/opt/pogo/		 ; (default is not to cd during start)
	;nocleanup=true              ; (don't clean up tempfiles at start;default false)
	;childlogdir=/tmp            ; ('AUTO' child log dir, default $TEMP)
	;environment=KEY="value"     ; (key value pairs to add to environment)
	;strip_ansi=false            ; (strip ansi escape codes in logs; def. false)

	; the below section must remain in the config file for RPC
	; (supervisorctl/web interface) to work, additional interfaces may be
	; added by defining them in separate rpcinterface: sections
	[rpcinterface:supervisor]
	supervisor.rpcinterface_factory = supervisor.rpcinterface:make_main_rpcinterface

	[supervisorctl]
	serverurl=unix:///tmp/supervisor.sock ; use a unix:// URL  for a unix socket
	;serverurl=http://127.0.0.1:9001 ; use an http:// url to specify an inet socket
	;username=user               ; should be same as http_username if set
	;password=123                ; should be same as http_password if set
	;prompt=mysupervisor         ; cmd line prompt (default "supervisor")
	;history_file=~/.sc_history  ; use readline history if available

	[program:webserver]
	command==/usr/bin/python /opt/PokeGo-Map/runserver.py -os -t 8 -l 'INITIAL LOCATION'
	process_name=Webserver
	numprocs=1
	directory=/opt/PokeGo-Map/
	startsec=15
	startretries=3
	autorestart=true
	stopwaitsecs=5
	stdout_logfile=/tmp/supervisor_webserver.log
	stderr_logfile=/tmp/supervisor_webserver.log

	[include]
	files = procs.d/*.ini

In this file, change `user=`, `directory=` and `command=` to reflect your username, directory where your `runserver.py` is stored, and change the LOCATION of your webserver thread.

Create file `~/supervisor/sample.ini`:

	[program:PokeGoMapWorkerWRK]
	command=/usr/bin/python /opt/PokeGo-Map/runserver.py -ns -l "LOC" -st 5 -t 1 -sd 3 -a ptc -u USER -p PASS
	numprocs=1
	directory=/opt/PokeGo-Map/
	startsec=15
	startretries=3
	autorestart=true
	stopwaitsecs=5
	stdout_logfile=/tmp/supervisor_workerWRK.log
	stderr_logfile=/tmp/supervisor_workerWRK.log

In this file, change the `directory=` line to point to the directory where your script is stored.

Create file `~/supervisor/gen-workers.sh`:

    #!/bin/bash
    
    #cleaning up directory
    rm -f procs.d/*.ini

    #PTC account prefix before the numbers
    prefix="PREFIXHERE"

    #variables
    worker=0
    account=0

    #loop
    while read -r line; do
      worker=$((worker+1))
      account=$((account+1))
      printf -v n "%02d" $worker
      cp sample.ini procs.d/worker_$n.ini
      sed -i'' "s/WRK/$n/" procs.d/worker_$n.ini
      sed -i'' "s/LOC/$line/" procs.d/worker_$n.ini
      sed -i'' "s/USER/$prefix$account/" procs.d/worker_$n.ini
    done < coords.txt


Create file `~/supervisor/coords.txt`:

	44.4908702, 26.0084664
	44.4652468, 26.0084664
	44.4396234, 26.0084664
	44.4140000, 26.0084664
	44.3883766, 26.0084664
	44.5036861, 26.0395188
	44.4780627, 26.0395188
	44.4524393, 26.0395188
	44.4268159, 26.0395188
	44.4011925, 26.0395188
	44.5165104, 26.0705790
	44.4908870, 26.0705790
	44.4652636, 26.0705790
	44.4396402, 26.0705790
	44.4140168, 26.0705790
	44.3883934, 26.0705790
	44.3627700, 26.0705790
	44.5293263, 26.1016451
	44.5037029, 26.1016451
	44.4780795, 26.1016451
	44.4524561, 26.1016451
	44.4268327, 26.1016451
	44.4012093, 26.1016451
	44.3755859, 26.1016451
	44.5165104, 26.1327183
	44.4908870, 26.1327183
	44.4652636, 26.1327183
	44.4396402, 26.1327183
	44.4140168, 26.1327183
	44.3883934, 26.1327183
	44.3627700, 26.1327183
	44.5036861, 26.1637714
	44.4780627, 26.1637714
	44.4524393, 26.1637714
	44.4268159, 26.1637714
	44.4011925, 26.1637714
	44.3755691, 26.1637714
	44.4908702, 26.1948309
	44.4652468, 26.1948309
	44.4396234, 26.1948309
	44.4140000, 26.1948309

***Don't be dumb, use your ACTUAL coordinates, ONE PER LINE, NO EMPTY LINES!***

Then run the gen-workers.sh script

    cd ~/supervisor/
    bash ./gen-workers.sh

You should now have a bunch of .ini files in `~/supervisor/procs.d/`

You can now do:

    cd ~/supervisor
    supervisord -c supervisor



