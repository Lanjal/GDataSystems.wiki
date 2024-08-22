# Server Setup
<p>A standard VPS server will be suitable to use GDataSystems if it has a PostgreSQL-Postgis database server, a web server, and a shiny server.  The server will be accessed by its IP address or domain name and the connection parameters such as database name, username and password.

<p>A standard VPS server will be suitable to host the database, web server, and shiny server. Here are the instructions on how to setup the server on a UBUNTU operating system.</p>
<b>Configuring the GDataSystems server</b><br>

<p><u>Installing PosgreSQL14</u></p>
<pre>sudo apt install postgresql postgresql-client</pre>

<p><u>Checking install</u></p>
<pre>systemctl status postgresql.service</pre>

<p><u>Replacing postgres user password (Optional)</u></p>
<pre>sudo -u postgres psql
postgres=# \password postgres 
postgres=# \q</pre>

<p><u>Installing postgis 3</u></p>
<pre>sudo apt install gnupg2
sudo apt install postgis postgresql-14-postgis-3</pre>

<p><u>Listening to all addresses  -Remember to open port 5432 </u></p>
<pre>sudo nano /etc/postgresql/14/main/postgresql.conf
listen_addresses = '*'   </pre>

<p><u>Set Client authentication (adjust properly, below is an example to a very permissive configuration).</u></p>
<pre>sudo nano /etc/postgresql/14/main/pg_hba.conf
# TYPE  DATABASE     USER       ADDRESS                 METHOD
host  all     all        127.0.0.1/32 	md5</pre>
<p><u>Restarting PostgreSQL</u></p>
<pre>systemctl restart postgresql.service</pre>

<p><u>Installing Apache2 and R</u></p>
 <pre>sudo apt install apache2
sudo apt install r-base
sudo apt-get install libpq-dev
sudo apt-get install gdal-bin proj-bin libgdal-dev libproj-dev</pre>

<p><u>Installing the necessary R packages</u></p>
<pre>sudo R
 install.packages('DT')
 install.packages('rpostgis')
 install.packages('terra')
 install.packages('leaflet')
 install.packages('leaflet.extras')
 install.packages('glue')
 install.packages('ggplot2')
 install.packages('shiny')
 install.packages('shinymanager')
 install.packages('dplyr')
 install.packages('rmarkdown')
 q()</pre>

<p><u>Installing shiny</u></p>
<pre>sudo apt-get install gdebi-core
wget https://download3.rstudio.org/ubuntu-18.04/x86_64/shiny-server-1.5.20.1002-amd64.deb
sudo gdebi shiny-server-1.5.20.1002-amd64.deb</pre>

<p><u>Configuring shiny as a server</u></p>
<pre>sudo a2enmod proxy
sudo a2enmod proxy_http sudo a2enmod proxy_wstunnel
nano /etc/apache2/sites-enabled/000-default.conf</pre>

<p><u>Add the following to the file at the end.<u></p>
<pre>      &lt;Proxy /shiny/&gt;
                Allow from localhost
        &lt;/Proxy&gt;
        ProxyPreserveHost On
        ProxyPass /shiny/ http://localhost:3838/
        ProxyPassReverse /shiny/ http://localhost:3838/
        DocumentRoot /var/www/html</pre>

<p><u>Add the following lines to the file /etc/shiny-server/shiny-server.conf</u></p>
<pre>disable_websockets true;
sanitize_errors off;disable_protocols xdr-streaming xhr-streaming iframe-eventsource iframe-htmlfile;</pre>

<p><u>Installing PHP</u></p>
<pre>sudo apt -y install software-properties-common
sudo add-apt-repository ppa:ondrej/php
sudo apt-get update
sudo apt -y install php7.4
sudo apt-get install php7.4-pgsql
sudo apt install php7.4-mbstring</pre>

<p>That’s it! The server is now configured and ready to receive the mineral exploration database. 
