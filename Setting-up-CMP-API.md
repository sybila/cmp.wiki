# Public

# Localhost
## Linux & XAMPP:
### Prepare API directory
1. Change to your XAMPP installation subdirectory that contains your web projects (typically _/opt/lampp/htdocs_) and execute `sudo git clone https://github.com/sybila/ecyano-api.git` in the folder 
2. Create writeable dirs _cache/proxies_ and _logs_ in _/opt/lampp/htdocs/ecyano-api_
3. Set database connection file /opt/lampp/htdocs/ecyano-api/app/settings.local.php
4. Execute `sudo composer install` in /opt/lampp/htdocs/ecyano-api/app
### Set Virtual Host
5. Change to XAMPP etc/ subdirectory (`cd /opt/lampp/etc`) and open httpd.conf file in a text editor (`gedit httpd.conf`), within the file, either find & uncomment the following line: `Include etc/extra/httpd-vhosts.conf`, or paste it in the file.
6. EDIT configuration file: Open httpd-vhosts.conf file in the etc/extra/ subdirectory of your XAMPP installation. Append following lines at the end of the file:
```html
<VirtualHost *:80>
	DocumentRoot "/opt/lampp/htdocs/"
        ServerName localhost
</VirtualHost>
<VirtualHost *:80>
 	ServerAdmin localhost
 	DocumentRoot "/opt/lampp/htdocs/ecyano-api/www"
 	ServerName localhost.eapi
</VirtualHost>
```

First block is default VH, used for all non-matched requests. Second sets up VH named localhost.eapi

7. Final step, change to Linux /etc directory and add the following line into the hosts file (gedit /etc/hosts):
`127.0.0.1	localhost.eapi`

8. Restart your server. Type localhost.eapi in your web browser, API version should pop up.