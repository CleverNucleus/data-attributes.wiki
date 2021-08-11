### Welcome
This wiki documents the following: 
 - Using Data Attributes as a dependency for your mod (Gradle) (Not Finished).
 - Changing attribute's default, minimum and maximum values, as well as their translation key (Not Finished).
 - Adding new attributes (Not Finished).
 - Modifying the contents of a living entity's attribute container (Not Finished).
 - Attribute Functions (Not Finished).
 - Attribute Properties (Not Finished).
 - Relevant Json formatting (Not Finished).
 - API structure and usage (Not Finished).

To navigate the wiki, please use the sidebar.

### Integrating Data Attributes
To add Data Attributes as a dependency to your mod, add the following to your `build.gradle`.
```
repositories {
    maven {
        url = "https://www.cursemaven.com"
    }
}
```
At the time of writing, Jitpack does not support Java 16 yet and cannot be used to get builds. Instead, cursemaven can be used.

```
dependencies {
    modImplementation "curse.maven:dataattributes-TODO:TODO"
}
```
Please note that Data Attributes requires Fabric API, so your `build.gradle` will have to accommodate that.