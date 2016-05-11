To install ECM into an existing Docker web server, there is a container available on Docker Hub.  You can find it at: https://hub.docker.com/r/gtremlor/ecm/

All instructions are included in the repository to get it up and running.  Please note, this container assumes three things:

* You already have Docker installed on your machine
* You have an existing web server container in your docker install running on port 80
* You are familiar with working with multiple containers

Assuming all of the above is true you can stop reading now and follow the instructions in the repository.

If you do not have an existing web server in your Docker install, and wish to have ECM responding on port 80, you will want to change some of the instructions in the repository. Please make the following changes if this is the case:

* Your RUN command should be as follows:
`sudo docker run --restart=always --name ecm -p 80:80 -p 443:443 -i -t -d gtremlor/ecm /bin/bash -c "/etc/rc.local && while true; do echo hello world; sleep 100; done"`
* Edit two files inside the folder: /usr/local/lib/python2.7/dist-packages/ecm/templates/ecm/auth/.  They are **password_reset_email.txt** and **activation_email.html**. You will want to remove all instances of ":800" to ensure emails sent to users have the correct links.
* Change the ALLOWED_HOSTS to just the server's IP address, not IP:800 as listed in the repository's instructions.