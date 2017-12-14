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
* Create the Apache site configuration file and .htaccess file (TBD, will live in this repository) and enable the site
```
sudo wget -P /etc/apache2/sites-available "http://example.com/github/web-frontend.conf"
wget -P /var/www/public/frontend "http://example.com/github/.htaccess"
sudo a2ensite web-frontend
```
* Restart the web server
```
sudo systemctl restart apache2
```
### Installation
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