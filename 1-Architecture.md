## Front-end 
The front-end of the _e-PRTR_ application is a single page _GIS_ _AngularJS_ application that uses a number of _REST_ services for data retrieval. 

#### Recommend reading
1. _AngularJS: Up and Running: Enhanced Productivity with Structured Web Apps_, Shyam Seshadri and Brad Green

## Back-end
The back-end of the _e-PRTR_ application is based on _Spring-MVC_ using _JPA_ 2.1 (_Hibernate_) as the data abstraction layer between the services and the database.

#### Querying the database
There are a number of ways to retrieve data from the database using JPA. In this project we use _JPA Named Queries_ and _JPA Criteria API_.

#### Recommend reading
1. _Pro JPA 2_, Mike Keith and Merrick Schincariol