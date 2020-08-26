# Pre-requisites
* Linux Operating System for hosting
* Docker for MySQL Database
* Apache 2.4.X with PHP installed and enabled
* Apache 2.4.X with mods access_compat and rewrite enabled
* PHP 7.2+ with Mysql 
* Git

note: This installation guide assumes you'll be installing the SDLT to /opt/SDLT

### Grabbing the source code
From your Linux command line, make a folder to house the code and download the SDLT code from GitHub
```
cd /opt/
git clone https://github.com/NZTA/SDLT
```
### Setting appropriate permissions and jumping shell
Depending on your distribution you maybe using the user `wwwrun.www` or `www-data.www-data`. Change the owner of the folder /opt/SDLT and all sub-folders/files to that user and swap to a shell for that user.

In Ubuntu 20.04 this would be:
_We also change ownership on /var/www as this can cause issues with composer if we don't_
```
chown -R www-data.www-data /opt/SDLT
chown -R www-data.www-data /var/www
su www-data -s /bin/bash
```

### Install remaining vendor modules with Composer
```
cd /opt/SDLT
composer install
```
When this completes you should receive the message
```
All modules updated!
```

### Configure Apache
This deployment is using a simple HTTP based connection. We're not covering any deployment of HTTPS/TLS/SSL in this tutorial. We do recommend that you do use HTTPS with appropriate protection.

Create the apache configuration file `/etc/apache2/vhosts.d/sdlt.conf`
If the "vhosts.d" directory does not exist, you can create the file within `/etc/apache2/sites-available` and symlink to `/etc/apache2/sites-enabled` or create the file in `/etc/apache2/sites-enabled`

A simple, usable configuration file is:
```
<VirtualHost *:80>
    ServerAdmin noreply@noreply.org
    ServerName sdlt.int

    DocumentRoot /opt/SDLT/public
    ErrorLog /var/log/apache2/sdlt-error_log
    CustomLog /var/log/apache2/sdlt-access_log combined

    HostnameLookups Off
    UseCanonicalName Off
    ServerSignature On
    <Directory "/opt/SDLT/public">
        Options Indexes FollowSymLinks MultiViews
        AllowOverride All
        Require all granted
    </Directory>
</VirtualHost>
```
Next, create the `assets` folder in `/opt/SDLT/public`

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

_Note: If you connect to the container soon after starting it. The mysql -p command may fail as the MySQL server has not fully initialized_

### Configuring the Environmental Variables
There is an example .env.example file on /opt/SDLT. Copy this with `cp .env.example .env` and then edit it.
```
# Example SDLT SilverStripe 4 settings file
# https://docs.silverstripe.org/en/4/getting_started/environment_management

# What kind of environment is this? One of "dev", "test" or "live"
# live is default because warnings on PHP 7.4 stop test from letting
# you login after a new setup
SS_ENVIRONMENT_TYPE="live"

# Database connection
SS_DATABASE_CLASS="MySQLDatabase"
SS_DATABASE_SERVER=127.0.0.1
SS_DATABASE_PORT=3306
SS_DATABASE_NAME=sdlt
SS_DATABASE_USERNAME=sdlt
SS_DATABASE_PASSWORD=sdltpassword

# The url for use by the CLI SAPI
SS_BASE_URL="https://my-sdlt.dept.govt.nz"
SS_DEFAULT_ADMIN_USERNAME="admin"
SS_DEFAULT_ADMIN_PASSWORD="admin"

# JIRA
JIRA_USERNAME="janedoe@dept.govt.nz"
JIRA_API_KEY="<Generated_By_JIRA>"
JIRA_ATLASSIAN_INSTANCE="https://mydept.atlassian.net"

# NGINX
NGINX_HOST=localhost

# PHP
PHP_VERSION=7.2

# MySQL
MYSQL_ROOT_PASSWORD=rootpassword
MYSQL_VERSION=5.7.30
```
### Silverstripe Setup
Next we'll setup the Silverstripe Database layout and import the default records.
From the command line, in `/opt/SDLT/` execute the following (note: SetupSDLTDataTask will take a few minutes to complete)
```
vendor/bin/sake dev/build flush=
vendor/bin/sake dev/tasks/HydrateCustomConfig
vendor/bin/sake dev/tasks/SetupSDLTDataTask
composer vendor-expose
```

### Accessing the Site
At this point, you can restart Apache and have SS pick up all changes/configurations required to run the SDLT.

The site can be accessed through http://sdlt.int (or the IP/hostname of your machine)

If you receive an error `SDLT/public/.htaccess: Invalid command 'Order',`, this is due to your Apache 2.4.X not having mod_access_compat enabled. Enabling this mod should allow it to work, but may not. If this does not, you will need to modify the .htaccess files to use the 2.4 syntax of `Require all denied`.

### Getting access to the Admin panel
Visiting `http://sdlt.int/admin?showloginform=1` should give you access to login with your admin credentials. If no login box appears, delete `/SDLT/app/_config/auth.yml` and restart apache.