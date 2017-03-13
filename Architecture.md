geeCommerce is a modular eCommerce System built with Java 8+. Per default geeCommerce runs with the following technologies:

* **MongoDB** - for saving your product data in a fast and flexible schemaless database.
* **SQL** - for saving your orders in a transaction safe database.
* **elastic** - enables fast searches and provides facetting.
* **Groovy** - adds higher flexibility to certain parts of your eCommerce application.
* **Jersey** - provides a standard for creating your REST API.
* **Freemarker** - provides you with a flexible templating system. Includes many simple to use directives and widgets for rapid templating.
* **Bootstrap** - provides a grid system for creating mobile friendly store views and admin panel.

## Directory Structure

    geeCommerce Home/
         |--- admin-panel/
         |--- core/
         |--- doc/
         |--- log/
         |--- modules/
         |--- projects/
         |--- tools/
         |--- webapp/

### Directories Explained

| Folder | Description |
| --- | --- |
| admin-panel | Root directory which contains the admin-panel web application. |
| core | Contains the micro-core that mainly consists of a thin layer for gluing the modules together and provides a common API for creating controllers, templates, rest-interfaces and deals with connection-handling. |
|  |  |