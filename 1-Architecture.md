## Front-end 
The front-end of the _e-PRTR_ application is a single page _GIS_ _AngularJS_ application that uses a number of _REST_ services for data retrieval. 

#### Recommend reading
1. _AngularJS: Up and Running: Enhanced Productivity with Structured Web Apps_, Shyam Seshadri and Brad Green

## Back-end
The back-end of the _e-PRTR_ application is based on _Spring-MVC_ using _JPA_ 2.1 (_Hibernate_) as the data abstraction layer between the services and the database.

#### Entity classes
An entity class can be auto-generated with Eclipse by right clicking the project and choosing the _JPA Tools > Generate Entities from Tables_ menu item. Note that even optional fields are generated as primitives, - so those fields should be manually changed to the corresponding wrapper classes. Also an @Id annotation is required for any entity class, which indicates the primary key of the table being mapped.

#### Named queries
_JPA Named Queries_ should be preferred over _JPA Queries_ (a.k.a. inline queries).

#### Querying the database
There are a number of ways to retrieve data from the database using JPA. In this project we use _JPA Named Queries_ and _JPA Criteria Queries_.

1. _JPA Named Queries_ 
  * should be used for all simple queries such as _find by name_ and _find all_ etc 
  * ex. [eea.eprtr.dao.LovCountryRepository#get](../blob/master/src/main/java/eea/eprtr/dao/LovCountryRepository.java)
2. _JPA Criteria Queries_
  * should be used for all complex queries such as complex filtering queries
  * ex. [eea.eprtr.dao.FacilitySearchController#facilitySearch](../blob/master/src/main/java/eea/eprtr/controller/FacilitySearchController.java)


#### Recommend reading
1. _Pro JPA 2_, Mike Keith and Merrick Schincariol