# Public

# Localhost
## Linux & XAMPP:
### Prepare API directory
1. Change to your [XAMPP](https://www.apachefriends.org/index.html) installation subdirectory that contains your web projects (typically _/opt/lampp/htdocs_) and execute `sudo git clone https://github.com/sybila/ecyano-api.git` in the folder 
2. Create writeable dirs **cache/proxies** and **logs** in _/opt/lampp/htdocs/ecyano-api_
3. Set the database connection file _/opt/lampp/htdocs/ecyano-api/app/**settings.local.php**_
4. Execute `sudo composer install` in _/opt/lampp/htdocs/ecyano-api/app_
### Set Virtual Host
5. Change to XAMPP _etc/_ subdirectory (`cd /opt/lampp/etc`) and open **httpd.conf** file in a text editor (`gedit httpd.conf`), within the file, either find & uncomment the following line: `Include etc/extra/httpd-vhosts.conf`, or paste it in the file.
6. EDIT configuration file: Open **httpd-vhosts.conf** file in the _etc/extra/_ subdirectory of your XAMPP installation. It may contain some virtual hosts by default, you can remove or comment those. Append following lines at the end of the file:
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

First block is default VH, used for all non-matched requests. Second sets up VH named localhost.eapi, you can adjust this name accordingly.

7. Final step, change to Linux _/etc_ directory and add the following line into the **hosts** file (`gedit /etc/hosts`):
**127.0.0.1	localhost.eapi**

8. Restart your server in the XAMPP panel. Type localhost.eapi in your web browser and the API version should pop up.