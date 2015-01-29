
## Make boxing/unboxing an error in eclipse
Auto-boxing are evil. To trigger an error message in eclipse for every boxing/unboxing incident then do the following

1. Go to Eclipse Preferences (Window > Preferences)
2. Go to Java > Compiler > Error and Warnings
3. Type _box_ in the text box below the text "Select the severity ..."
4. Choose Error in selector to the right of the text "Boxing and ..."
5. Click apply

This is also illustrated below:

![Make boxing/unboxing an error message in Eclipse](https://github.com/eea/eprtr2/blob/master/doc/box_unbox_error_eclipse.png)
