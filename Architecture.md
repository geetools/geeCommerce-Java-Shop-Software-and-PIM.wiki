geeCommerce is a modular eCommerce System built with Java 8+. Per default geeCommerce runs with the following technologies:

* **MongoDB** - for saving your product data in a fast and flexible schemaless database.
* **SQL** - for saving your orders in a transaction safe database.
* **elastic** - enables fast searches and provides facetting.
* **Groovy** - adds higher flexibility to certain parts of your eCommerce application.
* **Jersey** - provides a standard for creating your REST API.
* **Freemarker** - provides you with a flexible templating system. Includes many simple to use directives and widgets for rapid templating.
* **Bootstrap** - provides a grid system for creating mobile friendly store views and admin panel.
* **Quartz Scheduler** - for scheduling your cron-jobs.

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
| core | Contains the micro-core that mainly consists of a thin layer for gluing the modules together and provides a common API for creating controllers, templates, rest-interfaces etc and deals with connection-handling. |
| doc | Currently simply contains eclipse formatters for Java and JavaScript. |
| log | Directory for the app.log. |
| modules | All the core modules can be found here. Further local or external modules can also be placed in a sub-folder and linked into the project. |
| projects | Various projects / store-views are placed into this directory. |
| tools | Provides various tools for starting cron-jobs, linking modules or building the demo index. |
| webapp | Contains the main directory that your webserver will point to. |

#### admin-panel

    admin-panel/
         |--- src/
         |     |--- main/
         |     |     |--- webapp/
         |     |     |     |--- img/
         |     |     |     |--- lib/
         |     |     |     |--- locales/
         |     |     |     |--- scripts/
         |     |     |     |     |--- app/
         |     |     |     |     |     |--- core/
         |     |     |     |     |     |--- modules/
         |     |     |     |     |     |--- widgets/
         |     |     |     |     |--- css/
         |     |     |     |     |--- js/
         |     |     |     |     |--- vendor/

