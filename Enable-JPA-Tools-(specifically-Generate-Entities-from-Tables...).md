# Add driver definition for Microsoft SQL (jtds)

1. Go to Window > Preferences
2. Go to Data Management > Driver Definitions

![Eclipse Preferences - Driver Definitions](https://github.com/eea/eprtr2/blob/master/doc/preferences_driver_defs.png)
3. Click Add and fill out the tabs as shown below and click OK.

![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_nametype.png)
![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_jarlist.png)
![Eclipse Preferences - Add Driver Definition](https://github.com/eea/eprtr2/blob/master/doc/new_driver_definition_properties.png)

# Add Connection Profile
1. Goto Database Development perspective
2. Right-click on Database Connections and click New...
3. Choose Generic JDBC and name it EPRTRpublic and click Next

![New Connection Profile](https://github.com/eea/eprtr2/blob/master/doc/new_connection_profile.png)
4. Insert password 
5. Set a check mark in "Save password", "Connect when the wizard completes", and "Connect every time the workbench is started"
6. Click Test Connection
7. Click Finish

![New Connection Profile - Connect](https://github.com/eea/eprtr2/blob/master/doc/new_connection_profile_connect.png)

# Generate Entities from Tables
1. Right-click the project and select JPA Tools > Generate Entities from Tables
2. Select connection and schema and select the tables for which you wish to generate entities, and un-check "List generated classes in persistence.xml", and click Next twice

![Generate entities](https://github.com/eea/eprtr2/blob/master/doc/generate_entities.png)

3. Set the package to "eea.eprtr.model" and click Finish.

![Generate entities](https://github.com/eea/eprtr2/blob/master/doc/generate_entities_2.png)

