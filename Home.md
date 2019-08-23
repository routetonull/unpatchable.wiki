**usage: unpatchable.py [-h] -H HOSTNAME [-c COMMUNITY] [-d {y,n}] [-D DAYS]**

optional arguments:  
  -h, --help            show this help message and exit  

  -H HOSTNAME, --hostname HOSTNAME
                        IP Address / Hostname to check [REQUIRED]  

  -c COMMUNITY, --community COMMUNITY
                        SNMP Community (default 'public')

  -d {y,n}, --down {y,n}
                        Show only down interfaces (default n)

  -D DAYS, --days DAYS  Show only interfaces down for more than days (default 0)