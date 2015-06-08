### Change eXist db Port
* If running from the same machine, and eXist running with jetty, change jetty default port from 8080 (e.g. 8081) in /srv/exist2.2/tools/jetty/etc/jetty.xml
* <Set name="port"><SystemProperty name="jetty.port" default="8081"/></Set>

### Install Tomcat 7
* apt-get install tomcat7

### Download and Install Orbeon Forms 4.9
* cd /tmp
* wget https://github.com/orbeon/orbeon-forms/releases/download/tag-release-4.9-ce/orbeon-4.9.0.201505052329-CE.zip 
* unzip orbeon-4.9.0.201505052329-CE.zip
* mv orbeon-4.9.0.201505052329-CE orbeon
* cp ./orbeon/orbeon.war /var/lib/tomcat7/webapps
* cd /var/lib/tomcat7/webapps
* mkdir orbeon
* cd orbeon
* jar xvf orbeon.war

### Add Blumenbach Application
* cd orbeon/WEB-INF/resources/apps
* git clone https://github.com/christopher-johnson/orbeon-bb.git blumenbach

### Copy Local Configuration to Orbeon
* cd blumenbach/config
* cp properties-local.xml /var/lib/tomcat7/webapps/orbeon/WEB-INF/resources/config
* mv /var/lib/tomcat7/webapps/orbeon/WEB-INF/exist-conf.xml exist-conf.org
* mv /var/lib/tomcat7/webapps/orbeon/WEB-INF/web.xml web.org
* cp exist-conf.xml /var/lib/tomcat7/webapps/orbeon/WEB-INF
* cp web.xml /var/lib/tomcat7/webapps/orbeon/WEB-INF
* service tomcat7 restart

### Add exist-db data into eXist
* cd /srv/exist2.2/bin
* sudo ./client.sh
* Connect Admin Client to localhost:8081/xmlrpc
* create user orbeon password "orbeon" (set password in properties-local.xml)
* Restore data from blumenbach/exist-db

Browse to localhost:8080/orbeon/fr/ 



 


