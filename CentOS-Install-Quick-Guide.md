## No nonsense instructions for installing ECM on CentOS
This assumes for the most part a new bare image, tested with CentOS-7.1.  Please [[contact me|Home]] if there's issues.

***
Start with enabling EPEL to get supported packages for some dependencies

`yum install epel-release`

### Web server
Install a web server, only if starting from scratch

`yum install httpd mod_wsgi`

Open port 80 to the outside world (not available on all centos installs, if these fail, ignore)

`systemctl start firewalld` (check if the service is started or start if it isn't)

`firewall-cmd --add-service=http --permanent`

`systemctl restart firewalld`

`systemctl enable httpd`


### Database
`yum install mariadb-server` 

`systemctl enable mariadb.service`

`systemctl start mariadb`

`mysql_secure_installation` Set your db password here!  The password is saved in plain text, "ecm" is a fine choice for a dedicated server.  Security is done with access controls.  Defaults are OK for the rest of the options.

### Install pre-requisites

`yum groupinstall 'Development Tools`
`yum install -y libjpeg-devel zlib-devel python-devel`

### Django/python libs/support
You need these packages to be able to install ecm and use MySQL

`yum install python-pip MySQL-python`

### Main ECM install command: (puts it in /lib/python2.7/site-packages/ecm)
FYI if pip fails, the log is in ~/.pip/pip.log
`pip install django-appconf`

We will install ecm straight from GitHub.
`pip install https://github.com/evecm/ecm/archive/master.zip`

### Create a new database "ecm"
`echo create database ecm | mysql -u root -p`

### Create the ECM instance
`ecm-admin create /var/www/your-site-name`

Answer the questions as follows:
* mysql for db
* localhost for db server
* ecm for db name
* root for db user
* password as set above/before
* yoursite.com for ext host name
* A **valid** email address (ideally @yoursite.com) for the email addresses
** TDB Email server setup necessary?

### Initialize the instance and load the latest data
`ecm-admin init /var/www/your-site-name` *ignore the "FATAL ERROR"*

`ecm-admin load -f /var/www/your-site-name`

`ecm-admin load /var/www/your-site-name http://www.ggrog.com/yc118-1.mysql.bz2`

### Permissions
`chown -R apache /var/www/your-site-name`

### Add site config file to Apache
`cp /var/www/your-site-name/examples/apache_mod_wsgi_vhost.example /etc/httpd/conf.d/ecm.conf`

`systemctl restart httpd`

### Disable SELinux
Edit `/etc/selinux/config`

Set `SELINUX=disabled`

Finally, `reboot` to apply the changed configuration

### First site visit
* Insure your-site-name.com DNS name record is setup properly
* Go to your-site-name.com
* Login as admin/adminecm
* Add corp key
* Change admin password!!!

### Scheduler
`crontab -e -u apache`

add line:

`*/5 * * * *   /bin/ecm-admin manage /var/www/your-site-name update --cron --silent &> /dev/null`

### Done!