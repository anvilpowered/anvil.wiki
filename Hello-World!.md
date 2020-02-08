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

## Import Anvil

The next step is to tell Gradle which libraries to use. Right now, we want to import `api` and `common` from Anvil. To do this, your `build.gradle` should include the following code:

```
dependencies {
    implementation project(':Anvil:anvil-api')
    implementation project(':Anvil:anvil-common')
}
```

This tells Gradle that we want to use both `anvil-api` and `anvil-common` in our `common` module. After we have done this, we can start using classes from those modules in our module.