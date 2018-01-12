# Apache Configuration
_Status of this section: written from memory, not tested yet_

The `web-frontend` and the Middleware API it communicates with are both served by an Apache web server listening on port 80. To enable both applications to share the same port, they exist in two different directories that map to two different URL prefixes:

* The `web-frontend` is reachable at `/frontend`
* The Middleware API serving the frontend is reachable at `/frontend-api`.

## Web Frontend (`web-frontend`)
### System Setup
_These steps need to be completed only when the server is set up for the first time._
* Install the Apache 2.4 web server
```
sudo apt-get install apache2
```
* Enabled the Apache module `mod_rewrite`
```
sudo a2enmod rewrite
```
* Create a group for web files and the directory structure
```
sudo groupadd frontend
sudo mkdir -p /var/www/public/frontend
sudo chgrp -R frontend /var/www/public/frontend && sudo chmod 2775 /var/www/public/frontend
```
* Create the Apache site configuration file and .htaccess file, disable the apache default site and enable the frontend site configuration
```
sudo wget -P /etc/apache2/sites-available "https://raw.githubusercontent.com/semproj-tierversuche/meta/master/apache2-config/frontend.conf"
sudo wget -P /var/www/public/frontend "https://raw.githubusercontent.com/semproj-tierversuche/meta/master/apache2-config/.htaccess"
sudo a2dissite 000-default
sudo a2ensite frontend
```
* Restart the web server
```
sudo systemctl restart apache2
```
### Installation/Update
_These steps need to be completed every time updated code is deployed._
1. **Prepare the source code:** In a directory where Angular is set up and working, switch to the desired branch with git, for example:
```
git checkout develop && git pull
```
2. **Build the Angular application:** 
```
ng build --base-href=/frontend/
```
3. **Copy the resulting files into the web directory:**
```
cp -R dist/* /var/www/public/frontend/
```

## Web API (`middleware/frontend`)
### System Setup
_These steps need to be completed only when the server is set up for the first time._

* Install the Apache 2.4 web server and the `wsgi` module (will be automatically enabled during installation), enable the apache headers module
```
sudo apt-get install apache2 libapache2-mod-wsgi-py3
sudo a2enmod headers
```
* Create group
```
sudo groupadd middleware
```
* Create the Apache site configuration file and .htaccess file (TBD, will live in this repository) and enable the site
```
sudo wget -P /etc/apache2/sites-available "https://raw.githubusercontent.com/semproj-tierversuche/meta/master/apache2-config/frontend-api.conf"
sudo a2ensite frontend-api
```
* Clone the repository
```
cd /var/www
sudo git clone https://github.com/semproj-tierversuche/middleware.git
cd middleware
sudo git checkout develop
```
* Create symbolic link and set permissions
```
cd /var/www
sudo ln -s middleware/frontend frontend-api
sudo chgrp -R middleware middleware frontend-api
sudo chmod -R g+w middleware frontend-api
```
### Installation/Update
_These steps need to be completed every time updated code is deployed._
* [Install Dependencies](https://github.com/semproj-tierversuche/middleware/tree/frontend/frontend)
* Pull updated code
```
cd /var/www/middleware
sudo git pull --ff-only
```
* Reload Apache
```
sudo systemctl reload apache2
```