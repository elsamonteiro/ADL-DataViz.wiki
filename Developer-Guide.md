***

This **Developer Guide** gives you precisely all the ideas behind the development scenes. It is composed of [Installation](#installation), [Architecture](#architecture), and [Back-end site](#back-end-site). These will help you understand comprehensively and be able to develop [further functions](https://github.com/lvarayut/S5/wiki/Further-Development) for this project.

##Installation
The installation for this project is incredibly easy. We provide some commands that you can run using your own command line tool. 

Firstly, you need to pull our codes from Github, make sure that you already installed git on your operation system, then, put them into your [localhost](http://en.wikipedia.org/wiki/Localhost). Open your command line tool and submit the following code:

`git clone https://github.com/elsamonteiro/ADL-DataViz.git`

Now, you must install dependencies of our project, it takes for a while to install them:

```
php composer.phar self-update 
php composer.phar install
```
Make `app/cache` and `app/logs` writable (`chmod -R 777`).

Make sure Symphony is working: execute `php app/check.php`, and fix the reported errors and warnings.

At this point, you should get the codes ready for developing. However, you could not be able run the site yet because the database is not already installed. So, you must setup the your database username/password. The chosen user **must have database creation privileges**. Open the **parameters.yml** file

```yml
# app/config/parameters.yml
parameters:
    database_driver: pdo_mysql
    database_host: 127.0.0.1
    database_port: null
    database_name: visplat
    database_user: root            #Change it to be your own MySQL database username
    database_password: null        #Change it to be your own MySQL database password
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

That's it for the procedure of installation. Now, let's open <http://localhost/ADL-DataViz/web/app_dev.php> to see our beautiful web page! 

**NOTE:** You can use the default administrator account -  username and password are "admin".

##Architecture

The architecture is composed of four independent layers - **User interface**, **Security**, **Content processing**, and **Content provider** layer. We intently designed these independent layers  for the sake of separately developing, testing, and deploying. This means that you can have small teams working on deferent tasks without interruptions from each other. 

<p align="center">
<img src="https://googledrive.com/host/0B1dk2UFQSRerVGJIaFdXeTF2Z3c/S5-Architecture.png" alt="S5-Archritecture"/>
</p>

* **User interface layer** - Contains deferent graphic user interface types. _(View)_
* **Security layer** - Authenticate and Authorize a user by using [Symfony Security System](http://symfony.com/doc/current/book/security.html)
* **Content processing layer** - is the glue between **User interface layer** and **Content provider layer**. It is used to generate/filter data for a requested graph. _(Controller)_
* **Content provider layer** - Deals with fetching data from the database and also importing new data. _(Model)_

You can notice that our architecture follows the concept of **Model-View-Controller**, [MVC](http://en.wikipedia.org/wiki/Model–view–controller) as well.   

##Back-end site

The **Back-end site** is developed by using  [SonataAdminBundle](https://github.com/sonata-project/SonataAdminBundle) which provides many good tools for dealing with adding/updating/deleting data in the database. 
In our back-end site, we have developed two components for the sake of managing **Users** and **Roles**. Please take a look at files placed in the **/htdocs/S5/src/Enstb/Bundle/VisplatBundle/Administrator** 