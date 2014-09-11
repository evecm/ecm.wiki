Full text coming soon!
In the meantime:
* [Instructions at the old site](http://eve-corp-management.org/projects/ecm/wiki/InstallationInstructions)
* [[CentOS quick guide|CentOS-Install-Quick-Guide]]

Quick "I know what I'm doing" guide:
* `pip install ecm` deps may require gcc
* `ecm-admin create /path/to/your/new/instance` ...follow the prompts
* Create your database 
* Setup the Apache virtual host (see /your/inst/examples/apache_mod_wsgi_vhost.example)
* Browse to your site, login with admin/adminecm and do the initial setup
* Set a cron job `*/5 * * * * /bin/ecm-admin manage /var/www/your-site-name update --cron --silent &> /dev/null`

Quick upgrade:
* `pip install --upgrade --no-deps ecm`
* `ecm-admin upgrade /your/instance`
* `ecm-admin load /your/instace data-dump-file`