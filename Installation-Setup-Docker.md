# Pre-requisites
* Linux Operating System for hosting
* Docker
* Git

note: This installation guide assumes you'll be installing the SDLT to /opt/SDLT

### Grabbing the source code
From your Linux command line, make a folder to house the code and download the SDLT code from GitHub
```
cd /opt/
git clone https://github.com/NZTA/SDLT
```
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
### Starting the docker containers
Now we'll change into the SDLT folder and execute the docker compose script to build and start the containers
```
cd /opt/SDLT
docker-compose up -d
```
This will take 3-5 minutes to start on the first run as the PHP container will be building and installing the different modules and components required. You can check on the progress with
```
docker logs -f sdlt_php
```
When you see the message `NOTICE: ready to handle connections` this means the container has finished instantiating.

### Accessing the Site
At this point, you can restart Apache and have SS pick up all changes/configurations required to run the SDLT.

The site can be accessed through http://sdlt.int (or the IP/hostname of your machine)

If you receive an error `SDLT/public/.htaccess: Invalid command 'Order',`, this is due to your Apache 2.4.X not having mod_access_compat enabled. Enabling this mod should allow it to work, but may not. If this does not, you will need to modify the .htaccess files to use the 2.4 syntax of `Require all denied`.

### Getting access to the Admin panel
Visiting `http://sdlt.int/admin?showloginform=1` should give you access to login with your admin credentials.