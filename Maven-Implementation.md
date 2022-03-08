
I haven't published anywhere else yet so for now, you can either:
* Download the jar from from github [Releases](https://github.com/gniftygnome/cooldown-coordinator/releases) and install it locally.
- or -
* Configure your project to download from github [Packages](https://github.com/gniftygnome?tab=packages&repo_name=cooldown-coordinator):

Edit your build.gradle and set the following:

```
repositories {
    maven {
        [...]

        url "https://maven.pkg.github.com/gniftygnome/cooldown-coordinator"
        credentials {
            username = project.findProperty("gpr.user") ?: System.getenv("USERNAME")
            password = project.findProperty("gpr.key") ?: System.getenv("TOKEN")
        }
    }
}

dependencies {
    [...]

    modImplementation "net.gnomecraft:cooldown-coordinator:${project.cooldowncoordinator_version}"
}
```