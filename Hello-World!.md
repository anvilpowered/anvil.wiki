Let's start writing! This guide will assume that you're using IntelliJ IDEA. Additionally, as stated in [creating a project](https://github.com/MilSpecSG/Anvil/wiki/Creating-a-project), this guide will follow the development of a plugin called `SimplePvp`. Wherever you see that name, just replace it with your project name.

## Common module

The first step is to create a new `common` module.

1. Right-click your root project directory
2. New > Module
3. Select `Gradle`
4. Make sure `Module SDK` is `Project SDK` (Java 1.8)
5. Make sure Kotlin DSL build script is disabled
6. Make sure only java is selected under Additional Libraries and Frameworks
7. Click next
8. Set `name` as `common`
9. Click finish

Next, we'll create our first class

1. In common, open src > main > java
2. Right-click java > new > Java Class

Type `<groupid>.<artifactid>.plugin.<artifactid (camelcase)>`. For `SimplePvp`, this is

```
rocks.milspecsg.simplepvp.plugin.SimplePvp
```

In that same package, let's create a class called `SimplePvpPluginInfo`.

## Import Anvil

The next step is to tell Gradle which libraries to use. Right now, we want to import `api` and `common` from Anvil. To do this, your `build.gradle` (the one inside `common`) should include the following code:

```groovy
repositories {
    mavenCentral()
    maven { url 'https://repo.spongepowered.org/maven' }
}

dependencies {
    implementation project(':Anvil:anvil-api')
    implementation project(':Anvil:anvil-common')
    implementation guice
}
```

This tells Gradle that we want to use both `anvil-api` and `anvil-common` in our `common` module. After we have done this, we can start using classes from those modules in our module. Refresh Gradle by clicking the blue elephant or by going to the Gradle tab on the right and clicking the refresh icon. If you get the error

```
A problem occurred evaluating project ':common'.
> Project with path ':Anvil:anvil-api' could not be found in project ':common'.
```

Make sure you have added Anvil to your `settings.gradle` as defined in [creating a project](https://github.com/MilSpecSG/Anvil/wiki/Creating-a-project). (Note that there should also now be an `include 'common'` line)

## Setting up PluginInfo

Implementations of `PluginInfo` are meant to store the plugin's attributes in `public static final` fields so that they can be used in annotations too. Below is an (incomplete) example of one such implementation.

```java
public class SimplePvpPluginInfo<TString, TCommandSource> implements PluginInfo<TString> {
    public static final String id = "simplepvp";
    public static final String name = "SimplePvp";
    public static final String version = "$modVersion";
    public static final String description = "A plugin that tracks kills and deaths";
    public static final String url = "https://github.com/AnvilPowered/SimplePvp";
    public static final String[] authors = {"Cableguy20"};
    public static final String organizationName = "AnvilPowered";
    public static final String buildDate = "$buildDate";
    public TString pluginPrefix;

    @Inject
    public void setPluginPrefix(StringResult<TString, TCommandSource> stringResult) {
        pluginPrefix = stringResult.builder()
            .blue().append("[")
            .aqua().append(name)
            .blue().append("] ")
            .build();
    }

... getters and setters not included ...
```

## Extending CommonPlugin

The next step is to extend the `CommonPlugin` interface. Make sure to define your own type parameter to pass along to `CommonPlugin`. It should look something like this:

```java
public class SimplePvp<TPluginContainer> extends CommonPlugin<TPluginContainer> {

    @Inject
    public SimplePvp(Injector injector) {
        super(SimplePvpPluginInfo.id, injector);
    }
}
```

