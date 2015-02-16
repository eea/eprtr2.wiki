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
7. Select the first option (Automatically configure JDT ...)
8. Click OK

![Install m2e-apt in Eclipse Market place](https://github.com/eea/eprtr2/blob/master/doc/preferences_apt.png)
