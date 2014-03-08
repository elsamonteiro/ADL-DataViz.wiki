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

##Web service for import system