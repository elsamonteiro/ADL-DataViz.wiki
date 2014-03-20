This **Installation Guide** guides you through the installation process of the web server for the monitoring of elderly people through home automation data. The process is detailed for Ubuntu users, using an Apache server. 

### Set the environment
At first, make sure you have the necessary tools. 
* Apache 2 `sudo apt-get install apache2`
* PHP5 `sudo apt-get install libapache2-mod-php5`
* MySQL `sudo apt-get install libapache2-mod-auth-mysql php5-mysql`
* Some tools for PHP `sudo apt-get install php5-intl php5-curl php5-apc`


Get composer and install it: 

```
curl -sS https://getcomposer.org/installer | php
sudo mv composer.phar /usr/local/bin/composer
```

Start the Apache server: `sudo service apache2 restart`

### Get the website running
Go to the root directory of localhost (`/var/www`), and get the sources: `git clone https://github.com/juliesoulas/S5.git`

Install the dependencies of the project :
```
composer update
composer install
```

Make `app/cache` an `app/logs` writable (`chmod -R 777`).

Make sure Symphony is working: execute `php app/check.php`, and fix the reported errors and warnings.

At this point, you have the codes ready for developing. However, in order to get the website running, you need to install the database. So, you must setup the your database username/password. Open the `app/config/parameters.yml` file :
```yml
# /htdocs/S5/app/config
parameters:
    database_driver: pdo_mysql
    database_host: 127.0.0.1
    database_port: null
    database_name: visplat
    database_user: root            #Change it to be your own database username
    database_password: null        #Change it to be your own database password
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: null
    mailer_password: null
    locale: en
    secret: ThisTokenIsNotSoSecretChangeIt
```

Now, let's create the database and tables by using the following command: 

`php app/console doctrine:database:create`

`php app/console doctrine:schema:create`

The database is currently installed. We also provided some default data for the good starting point:

`php app/console doctrine:fixtures:load`

That's it for the procedure of installation. Now, let's open <http://localhost/S5/web/app_dev.php> to access the web page! 

**NOTE:** You can use the default administrator account -  username and password are "admin".