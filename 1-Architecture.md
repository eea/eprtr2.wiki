## Front-end 
The front-end of the _e-PRTR_ application is a single page _GIS_ _AngularJS_ application that uses a number of _REST_ services for data retrieval. 

#### Translation
For the moment, we only support English but we might need to support other languages. 
Titles, text, tooltips etc. are stored in a JSON file and integrated using the _translationService_ which is defined in: [home.js](../blob/master/src/src/main/webapp/views/home/home.js).

The current resource file can be found here: ([eprtr-resource_en-gb.json](../blob/master/src/main/webapp/translations/eprtr-resource_en-gb.json)).

The resource file is divided into main areas: 
```
{"Main Area 1": 
   {
       "key1": "Value", 
       "key2": "Value" ...
   }, 
   "Main Area 2": 
   {
       "key1": "Value" ...
}
```

It is optional to add a Main Area in the translationService call. If a Main Area is provided only the key, value pais for that is returned, otherwise the entire resource file will be returned. 

```
translationService.get('Main Area 1').then(function (data) {
    $scope.translation_main_area_1 = data;
});
```

#### Testing

The frontend contains logic, so it should be tested as well. 

The tests are expressed as _Jasmine_ specs (see [Jasmine introduction](http://jasmine.github.io/2.0/introduction.html)).

Example: 

[activity-search-filter_test.js](../blob/master/src/main/webapp/components/activity-search-filter/activity-search-filter_test.js)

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

#### Testing

For the backend JUnit tests we use the _Unitils JUnit4 test class runner_ which enables the test to use the _@DataSet_ annotation to import test data and the _@SpringApplicationContext_ annotation to initialize the spring application context.

The backend tests require that tables/views involved has been initialized using Liquibase. The initialization is done as part of the _Maven_ build.

The tables/views are configured in [changelog-master.xml](../blob/master/database/changelog-master.xml) and files included by this file.

##### Testing the Controller

Example: 

[NaceActivityControllerTest.java](../blob/master/src/test/java/eea/eprtr/controller/NaceActivityControllerTest.java)

##### Testing the Repository
 
Example: 

[NaceActivityRepositoryTest.java](../blob/master/src/test/java/eea/eprtr/dao/NaceActivityRepositoryTest.java)

#### Recommend reading
1. _Pro JPA 2_, Mike Keith and Merrick Schincariol