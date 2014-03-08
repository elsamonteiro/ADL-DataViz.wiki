***

The **Further Development** are written to give you ideas to improve our system. There are three main parts - [Role hierarchy](#role-hierarchy), [Graphs & Charts](#graphs-and-charts), and [Web service for import system](#web-service-for-import-system).

##Role hierarchy
[Role hierarchy](http://symfony.com/doc/current/book/security.html#hierarchical-roles) is a definition of role inheritance rules. In our case, there are four different name of roles - **Administrator**, **Doctor**, **Patient**, and **Family**. These roles should be manually added to be the same as roles placed in the **Role table**. 

``` yml
# /htdocs/S5/app/config/security.yml
security:
    # Role name: [your list of privileges]
    role_hierarchy:
        Administrator: [ROLE_SUPERADMIN]
        Doctor: [ROLE_USER, ROLE_ADMIN]
        Patient: ROLE_USER
        Family: ROLE_USER
```

Therefore, it is not quite convenient to manually add/modify/delete it every time we change the role in our database. We have been planning to let the **Symfony2** read the role directly from database. This is not difficult to be done, **Symfony2** has very good document explained [how to manage roles in the database](http://symfony.com/doc/current/cookbook/security/entity_provider.html#managing-roles-in-the-database)


##Graphs and charts

There are many types of graph and chart that can be developed for providing more point of view in data. For example:

* History of positions
* History of trajectories
* Heat map of patient's position
* Activities of daily living of each sensor

##Web service for import system

The system is currently included the import system, **DataManagementBundle**. It is independent from our main visualization platform, **VisplatBundle**. Therefore, it is easily to be improved and developed more features. We propose such features to make it more powerful: 

* Reads many file types - TXT, CSV, TSV, XML, and etc.
* Supports all the main structures of file.
* Provides functions for fetching/updating/deleting specific data in database.

Moreover, it could be nice to develop it as either a **Web service** or a [Service Container](http://symfony.com/doc/current/book/service_container.html#what-is-a-service). The **Service** makes the import system available to be used everywhere in our system, this would be very convenient. 