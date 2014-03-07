***

This **Developer Guide** gives you precisely all the ideas behind the development scenes. It is composed of [Installation](#installation), [Architecture](#architecture), and [Back-end site](#back-end-site). These will help you understand comprehensively and be able to develop further functions for this project.

##Installation
The installation for this project is incredibly easy. We provide some commands that you can run using your own command line tool. 

Firstly, you need to pull our codes from Github, make sure that you already installed git on your operation system, then, put them into your [localhost](http://en.wikipedia.org/wiki/Localhost). Open your command line tool and submit the following code:

`git clone https://github.com/lvarayut/S5.git`

At this point, you should get the codes ready for developing. However, you should not run the site yet because the database is not installed. So, you must setup the your database name/password. Open the **parameters.yml** file

```yml
# /htdocs/S5/app/config
parameters:
    database_driver: pdo_mysql
    database_host: 127.0.0.1
    database_port: null
    database_name: visplat
    database_user: root
    database_password: null
    mailer_transport: smtp
    mailer_host: 127.0.0.1
    mailer_user: null
    mailer_password: null
    locale: en
    secret: ThisTokenIsNotSoSecretChangeIt
```

Let's install the database. 

`php app/console doctrine:database:create`

The database is currently install

##Architecture

##Back-end site