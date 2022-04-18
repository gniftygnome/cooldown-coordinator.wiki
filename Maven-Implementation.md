
I haven't published to a proper maven repository yet but for now, you can do any of:
1. Download the jar from from github [Releases](https://github.com/gniftygnome/cooldown-coordinator/releases) and install it locally.
2. Use the Cursemaven plugin to fetch from [Curseforge](https://www.curseforge.com/minecraft/mc-mods/cooldown-coordinator/files).
3. Configure your project to download from github [Packages](https://github.com/gniftygnome?tab=packages&repo_name=cooldown-coordinator):

## Dependency or JiJ

If you want to depend on the Cooldown Coordinator jar being separately installed, use just modImplementation:
```modImplementation "net.gnomecraft:cooldown-coordinator:0.3.0"```

If you want to jar-in-jar Cooldown Coordinator (to distribute it as part of your mod), wrap with include():
```include(modImplementation("net.gnomecraft:cooldown-coordinator:0.3.0"))```

## (2) Cursemaven Plugin

Edit your build.grade and set the following (pick an ID from the table below for the last component):
| Version | Curseforge ID |
| ----- | ------- |
| 0.1.0 | 3694114 |
| 0.2.0 | 3695804 |
| 0.2.1 | 3697367 |
| 0.3.0 | 3757479 |

```
repositories {
    [...]
    maven {
        url "https://www.cursemaven.com"
        content {
            includeGroup "curse.maven"
        }
    }
}

dependencies {
    [...]

    // Include Cooldown Coordinator 0.3.0 via cursemaven
    include(modImplementation("curse.maven:cooldown-coordinator-594072:3757479"))
}
```

## (3) Github Packages

Edit your build.gradle and set the following:

```
repositories {
    [...]
    maven {
        url "https://maven.pkg.github.com/gniftygnome/cooldown-coordinator"
        credentials {
            // Check out the instructions here for ideas:
            // https://docs.github.com/en/packages/working-with-a-github-packages-registry/working-with-the-gradle-registry
            username = project.findProperty("gpr.user") ?: System.getenv("USERNAME")
            password = project.findProperty("gpr.key") ?: System.getenv("TOKEN")
        }
    }
}

dependencies {
    [...]

    modImplementation "net.gnomecraft:cooldown-coordinator:0.3.0"
}
```
