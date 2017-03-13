geeCommerce is a modular eCommerce System built with Java 8+. Per default geeCommerce runs with the following technologies:

* **MongoDB** - for saving your product data in a fast and flexible schemaless database.
* **SQL** - for saving your orders in a transaction safe database.
* **elastic** - enables fast searches and provides facetting.
* **Groovy** - adds higher flexibility to certain parts of your eCommerce application.
* **Jersey** - provides a standard for creating your REST API.
* **Freemarker** - provides you with a flexible templating system. It includes many simple to use directives and widgets for rapid templating.
* **Bootstrap** - provides a grid system for creating mobile friendly store views and admin panel.
* **Quartz Scheduler** - for scheduling your cron-jobs.

The architecture is so modular that the micro-core actually knows nothing of the business-logic being executed. It simply provides the framework for gluing the modules together and manages the database connections. In order to understand how the project has been organized, have a look at the directory structure below.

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

#### admin-panel/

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


| Folder (relative to src/main/webapp) | Description |
| --- | --- |
| img | Common images. |
| lib | Common js and css files. |
| locales | Default language files for English and German. |
| scripts/app/core | Core modules for attributes, configuration, url-rewrites etc. |
| scripts/app/modules | Admin functionality for other core modules, such as catalog, customers, orders, CMS, asset management etc. |
| scripts/app/widgets | Contains reusable widgets. |
| scripts/css | Common app css files. |
| scripts/js | Common app js files. |
| scripts/vendor | Contains all external libraries and the geeCommerce admin functionality, including many reusable knockout bindings. |

#### core/

    core/
         |--- src/
         |     |--- main/
         |     |     |--- java/
         |     |     |--- resources/


| Folder (relative to src/main) | Description |
| --- | --- |
| java | Contains the complete core java library. |
| resources | Contains other none-java files. |

#### modules/

    modules/
         |--- core/
         |     |--- catalog/
         |     |--- checkout/
         |     |--- customer/
         |     |--- dev/
         |     |--- general/
         |     |--- i18n/
    [ ... ]
         |--- ext/
         |--- local/

| Folder | Description |
| --- | --- |
| modules/core/ | Contains all core modules. |
| modules/ext/ | Contains modules downloaded from external provider. |
| modules/local/ | Contains self-coded custom modules. |

#### projects/

    projects/
         |--- demo/
         |     |--- conf/
         |     |--- custom/
         |     |     |--- classes/
         |     |     |--- resources/
         |     |     |--- src/
         |     |     |--- templates/
         |     |     |--- log/
         |     |     |--- modules/
         |     |--- web/
         |     |     |--- media/
         |     |     |--- skin/

| Folder | Description |
| --- | --- |
| projects/demo/conf/ | Contains system configuration specific to a project. |
| projects/demo/custom/classes/ | Contains the project's compiled classes. |
| projects/demo/custom/resources/ | Contains custom resources that will be available via the classpath. |
| projects/demo/custom/src/ | Contains project specific classes, which may include overridden core-functionality. |
| projects/demo/custom/templates/ | Contains project specific templates, which may include overridden core-templates. |
| projects/demo/log/ | Contains project specific log files. |
| projects/demo/modules/ | Contains linked modules. |
| projects/demo/web/media/ | Contains product media. |
| projects/demo/web/skin/ | Contains website theme files. |

