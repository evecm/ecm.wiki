## How to upgrade your installation of ECM ##

### Upgrade ECM itself ###
If you would like to use the most recent stable version of ECM, run the command

`pip install ecm`.

Otherwise use the command

`pip install git+https://github.com/evecm/ecm`

to use the latest development version from here at GitHub.

### Upgrade the ECM/Django database ###

`ecm-admin upgrade /path/to/your/instance`

### Load the latest static data export ###

If you are using MySQL or MariaDB and ECM 2.2.2 or later, you may get the latest SDE from Fuzzwork, which is reliably updated the day of an Eve patch.

`ecm-admin load /path/to/your/instance -f`

Otherwise, choose the dump file from http://www.ggrog.com/ that matches your database engine

`ecm-admin load /path/to/your/instance http://www.ggrog.com/releaseName.dbname.bz`

### Restart your web server ###

If using apache on a Debian/Ubuntu flavor, it's probably something like

`/etc/init.d/apache2 restart`

If you're on a CentOS/RedHet flavor, try

`systemctl httpd restart`