
You can do either of:
1. Download the jar from from github [Releases](https://github.com/gniftygnome/cooldown-coordinator/releases) and install it locally.
2. Use the [Gnomecraft maven archive](https://maven.gnomecraft.net/releases) in your project's gradle configuration.

## Dependency or JiJ

All forms of distribution of Cooldown Coordinator are explicitly allowed and intended.  You do not need to ask me first or give any form of credit.  If you feel like letting me know you are using the mod I would love to hear from you.  Likewise if you have any comments or criticisms about it.  My handle on Discord is ```gniftygnome#2324``` or just send an e-mail to ```gnifty@gnomecraft.net```.

If you want to depend on the Cooldown Coordinator jar being separately installed, use just modImplementation:
```modImplementation "net.gnomecraft:cooldown-coordinator:0.4.3"```

If you want to jar-in-jar Cooldown Coordinator (to distribute it as part of your mod), wrap with include():
```include(modImplementation("net.gnomecraft:cooldown-coordinator:0.4.3"))```

## Gnomecraft maven archive

Edit your build.gradle and set the following:

```
repositories {
    [...]
    maven {
        name = "Gnomecraft"
        url = "https://maven.gnomecraft.net/releases"
    }
}

dependencies {
    [...]

    modImplementation("net.gnomecraft:cooldown-coordinator:0.8.0-beta.4")
}
```
