## Enable JPA annotation processing in Eclipse

JPA annotation processing generates metadata classes for all entities in the project, that features type-safe dynamic queries. Enable it by performing the below steps.

1. Go to Eclipse Marketplace (Help > Eclipse Marketplace)
2. Search for apt
3. Install m2e-apt

![Install m2e-apt in Eclipse Market place](https://github.com/eea/eprtr2/blob/master/doc/marketplace_apt.png)

4. Restart Eclipse as requested
5. Go to Eclipse Preferences (Window > Preferences)
6. Go to Maven > Annotation Processing
7. Select the first option (Automatically configure JDT ...)
8. Click OK

![Install m2e-apt in Eclipse Market place](https://github.com/eea/eprtr2/blob/master/doc/preferences_apt.png)


