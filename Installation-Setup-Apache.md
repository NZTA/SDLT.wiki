# Pre-requisites
* Linux Operating System for hosting
* Docker for MySQL Database
* Apache 2.4.X
* PHP 7.2+
* Git

### Grabbing the source code
From your Linux command line, make a folder to house the code and download the SDLT code from GitHub
```
mkdir sdlt_deployment
cd sdlt_deployment
git clone https://github.com/NZTA/SDLT
```
note: For the rest of this tutorial, we'll use /sdlt_deployment as the path to your sdlt_deployment folder.

### Install remaining vendor modules with Composer
```
cd SDLT
composer install
```
When this completes you should receive the message
```
All modules updated!
```

### Configure Apache
This deployment is using a simple HTTP based connection. We're not covering any deployment of HTTPS/TLS/SSL in this tutorial. We do recommend that you do use HTTPS with appropriate protection.

Create the apache configuration file `/etc/apache2/vhosts.d/sdlt.conf`
If the "vhosts.d" directory does not exist, you can create the file within `/etc/apache2/sites-available` and sym-link to `/etc/apache2/sites-enabled` or create the file in `/etc/apache2/sites-enabled`

A simple, usable configuration file is:
```
<VirtualHost *:80>
    ServerAdmin noreply@noreply.org
    ServerName sdlt.int

    DocumentRoot /sdlt_deployment/SDLT/public
    ErrorLog /var/log/apache2/sdlt-error_log
    CustomLog /var/log/apache2/sdlt-access_log combined

    HostnameLookups Off
    UseCanonicalName Off
    ServerSignature On
    <Directory "/sdlt_deployment/SDLT/public">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
Next, create the `assets` folder in `/sdlt_deployment/SDLT/public`

Now, we need to change permissions on the folder where SDLT is stored so that Apache can correctly work with it. This is done with `chown -R wwwrun.www /sdlt_deployment/SDLT` or `chown -R www-data1.www-data /sdlt_deployment/SDLT` depending on distribution.

You can now attempt to access your SDLT installation through `http://sdlt.int`. You may need to add a localhost entry to ensure appropriate lookup.

If you receive an error `SDLT/public/.htaccess: Invalid command 'Order',`, this is due to your Apache 2.4.X not having mod_access_compat enabled. Enabling this mod should allow it to work, but may not. If this does not, you will need to modify the .htaccess files to use the 2.4 syntax of `Require all denied`.

### Other folder/web setup
Next you will want to visit `http://sdlt.int` to start the installation. If you had an issue with the `Order` command above, after visiting it once. Modify the `SDLT/public/resources/.htaccess` file to replace `Order` and `Deny` lines with 'Require all denied'.

### MySQL 8 Setup and Configuration
For the purposes of this installation, we'll be using MySQL8 within a Docker container to give us a quick database.
We will start a Docker container with MySQL8, then attach ourselves to it so we can enable remote login with password as this is disabled by default in version 8.
```
docker run --name sdlt-mysql -e MYSQL_ROOT_PASSWORD=rootpassword -p 3306:3306 -d mysql:8
docker exec -it sdlt-mysql bash
mysql -p
CREATE USER 'sdlt'@'%' IDENTIFIED BY 'sdltpassword';
GRANT ALL PRIVILEGES ON *.* TO 'sdlt'@'%';
ALTER USER 'sdlt'@'%' IDENTIFIED WITH mysql_native_password BY 'sdltpassword';
```

### Install Silverstripe
Now you can visit `http://sdlt.int` to install silverstripe. The database connection should work without issue.

### Getting access to the Admin panel
Visiting `http://sdlt.int/admin?showloginform=1` should give you access to login with your admin credentials. If no login box appears, delete `/SDLT/app/_config/auth.yml` and restart apache.

### Silverstripe Setup
Once that is all complete. From the `/sdlt_deployment/SDLT` folder, as user `wwwrun` execute:
```
vendor/bin/sake dev/build flush=
cd themes/sdlt
npm install
./node_modules/.bin/gulp build
cd ../../
composer vendor-expose
cd ../
```
Finally, you want to edit `SDLT/app/_config/theme.yml` to ensure the `sdlt` theme is enabled. This can be done by replacing `simple` with `sdlt` if you picked the `simple` theme during installation.

At this point, you can restart Apache and have SS pick up all changes/configurations required to run the SDLT.

### Importing Questions and Pillars from NZTA Set
The NZ Transport Agency is providing it's configuration for the SDLT as part of the Open Source product. This means you can import all of the questions and configuration the Transport Agency is using.

To do this....





