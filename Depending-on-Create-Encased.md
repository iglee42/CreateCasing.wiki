# Depending on Create Encased

**Depending on Create Encased require [Create Dependency](https://github.com/Creators-of-Create/Create/wiki/Depending-on-Create)**

### Create version: **0.5.1.f**
### Create Encased version: **1.5.0-ht3**
### Minecraft version: **1.18.2/1.19.2/1.20.1**

This page describes how a mod developer can add a dependency on Create Encased.

## Quick Access

**If you are an add-on developer**, you will need both a [development environment dependency](#development-environment-dependency) and a [production environment dependency](#production-environment-dependency).

**If you are not an add-on developer**, you will only need a [development environment dependency](#development-environment-dependency).

## Types of Dependencies

### Development Environment Dependency

This type of dependency is added to the Gradle buildscript so that Gradle and your IDE can find Create's code.

#### Configuration

Add the following code to your `build.gradle` file. It defines the tterrag Maven, where Create, Flywheel, and Registrate jars are hosted.

```groovy
repositories {
    maven {
        //Iglee's Repo
        url "http://maven.iglee.fr/releases"
        content {
            includeGroup "fr.iglee42"
        }
    }
}
```

Add the following code to your `build.gradle` file. It defines the Create Encased dependencies.


```groovy
dependencies {
    implementation fg.deobf("fr.iglee42:CreateCasing-${minecraft_version}:${create_casing_version}") { transitive = false }
}
```

Add the following properties to your `gradle.properties` file.

For 1.18.2
```properties
minecraft_version = 1.18.2
create_casing_version = 1.5.0-ht3
```

For 1.19.2
```properties
minecraft_version = 1.19.2
create_casing_version = 1.5.0-ht3
```

For 1.20.1
```properties
minecraft_version = 1.20.1
create_casing_version = 1.5.0-ht3
```

---
### Production Environment Dependency

This type of dependency is added to the `mods.toml` file so that Forge knows your mod will not work without a certain version of Create Encased. This type of dependency is only useful if a development environment dependency was also added. This type of dependency should not be added if your mod is able to work in a production environment without Create Encased.

#### Configuration

Add the following dependency definition to your `mods.toml` file, replacing `modid` with your mod's ID. This tells Forge that your mod depends on Create Encased. If Create Encased is not present, or is outdated, Forge will display an error screen explaining this to the user.

```toml
[[dependencies.modid]]
    modId="createcasing"
    mandatory=true
    versionRange="[1.5.0-ht3,)"
    ordering="NONE"
    side="BOTH"
```

<p align="center">This page is inspired from <a href="https://github.com/Creators-of-Create/Create/wiki/Depending-on-Create">Create Wiki Page</a></p>