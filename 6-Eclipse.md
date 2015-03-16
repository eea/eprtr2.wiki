Contents:

+ [Make boxing/unboxing an error in eclipse](#make-boxingunboxing-an-error-in-eclipse)
+ [Enable JPA annotation processing in Eclipse](#enable-jpa-annotation-processing-in-eclipse)
+ [Enable JPA Tools (specifically Generate Entities from Tables...)](#enable-jpa-tools-specifically-generate-entities-from-tables)
  + [Generate Entities from Tables](#generate-entities-from-tables)
+ [Setting up Tomcat in Eclipse](#setting-up-tomcat-in-eclipse)
  + [Running the Tomcat server instance](https://github.com/eea/eprtr2/wiki/6-Eclipse#running-the-tomcat-server-instance)


## Make boxing/unboxing an error in eclipse

Auto-boxing is evil. To trigger an error message in eclipse for every boxing/unboxing incident then do the following

1. Go to Eclipse Preferences (Window > Preferences)
2. Go to Java > Compiler > Error and Warnings
3. Type _box_ in the text box below the text "Select the severity ..."
4. Choose Error in selector to the right of the text "Boxing and ..."
5. Click apply

This is also illustrated below:

![Make boxing/unboxing an error message in Eclipse](https://github.com/eea/eprtr2/blob/master/doc/box_unbox_error_eclipse.png)

## Enable JPA annotation processing in Eclipse

JPA annotation processing generates metadata classes for all entities in the project, that features type-safe dynamic queries. Enable it by performing the below steps.

1. Go to Eclipse Marketplace (Help > Eclipse Marketplace)
2. Search for apt
3. Install m2e-apt

![Install m2e-apt in Eclipse Market place](https://github.com/eea/eprtr2/blob/master/doc/marketplace_apt.png)

4. Restart Eclipse as requested
5. Go to Eclipse Preferences (Window > Preferences)
6. Go to Maven > Annotation Processing
7. Select the third option (Do not ...)
8. Click OK

![Install m2e-apt in Eclipse Market place](https://github.com/eea/eprtr2/blob/master/doc/preferences_apt.png)

## Enable JPA Tools (specifically Generate Entities from Tables...)

##### Add driver definition for Microsoft SQL (jtds)

1. Go to Window > Preferences
2. Go to Data Management > Driver Definitions

![Eclipse Preferences - Driver Definitions](https://github.com/eea/eprtr2/blob/master/doc/preferences_driver_defs.png)
3. Click Add and fill out the tabs as shown below and click OK.

![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_nametype.png)
![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_jarlist.png)
![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_properties.png)

##### Add Connection Profile

1. Goto Database Development perspective
2. Right-click on Database Connections and click New...
3. Choose Generic JDBC and name it EPRTRpublic and click Next

![New Connection Profile](https://github.com/eea/eprtr2/blob/master/doc/new_connection_profile.png)
4. Insert password 
5. Set a check mark in "Save password", "Connect when the wizard completes", and "Connect every time the workbench is started"
6. Click Test Connection
7. Click Finish

![New Connection Profile - Connect](https://github.com/eea/eprtr2/blob/master/doc/new_connection_profile_connect.png)

##### Generate Entities from Tables

1. Right-click the project and select JPA Tools > Generate Entities from Tables
2. Select connection and schema and select the tables for which you wish to generate entities, and un-check "List generated classes in persistence.xml", and click Next twice

![Generate entities](https://github.com/eea/eprtr2/blob/master/doc/generate_entities.png)

3. Set the package to "eea.eprtr.model" and click Finish.

![Generate entities](https://github.com/eea/eprtr2/blob/master/doc/generate_entities_2.png)

## Setting up Tomcat in Eclipse

1. Create a new Tomcat instance (and add the eprtr project in the second step).
2. Add a resource to the context.xml as described in README.md (use the one with the jtds driver). The tags must be replaced by proper values.
3. Disable automatic reloading for the Tomcat instance as illustrated below.

##### Disable automatic reloading for the Tomcat instance

1. Double-click the server instance.
2. In the overview tab expand the _Publishing_ section and select the _Automatically publish when resources change_ option (if not already selected).
3. In the modules tab click the _Edit..._ button and uncheck _Auto reloading enabled_ and click _Save_.
4. Press _Ctrl+S_

##### Running the Tomcat server instance

_Always start the server instance in debug mode (using the "Debug" menu item in the context-menu)._ 

Doing this will enable _JPDA HCR_ as described in [How to Set Up Hot Code Replacement with Tomcat and Eclipse](https://www.redfin.com/devblog/2009/09/how_to_set_up_hot_code_replacement_with_tomcat_and_eclipse.html) and [Eclipse WTP Tomcat hot deploy](https://ducquoc.wordpress.com/2010/11/06/eclipse-wtp-tomcat-hot-deploy/).



