
I haven't published anywhere else yet (CurseForge's maven implementation is incomprehensible to me) but for now, you can do either of:
* Download the jar from from github [Releases](https://github.com/gniftygnome/cooldown-coordinator/releases) and install it locally.
* Configure your project to download from github [Packages](https://github.com/gniftygnome?tab=packages&repo_name=cooldown-coordinator):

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

    modImplementation "net.gnomecraft:cooldown-coordinator:0.1.0"
}
```

A