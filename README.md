# Easy Sort API

This repository is a Maven repository for the [Easy Sort](https://github.com/imndllnuri/easy-sort) jars. Add-on authors use it to compile against Easy Sort without copying jars into their project.

The API is the package `com.easysort.api`:

| Class | What for |
|---|---|
| `EasySortAddon` | The class your add-on implements |
| `EasySortRegistrar` | Adds tabs, talents, upgrades, and buttons with keys |
| `EasySortApi` | `registerAddon` (NeoForge), `hasTalent`, `onTalentUsable`, `issueKey` |

You also use `Talent`, `Upgrade`, `DeskLayout` and `AddonAction` from `com.easysort.core`. The guide is on the [wiki page "Writing an Add-on"](https://github.com/imndllnuri/easy-sort/wiki/Writing-an-Add-on).

## Use it

In your `build.gradle` (the same lines for Fabric Loom and for NeoForge ModDevGradle):

```gradle
repositories {
    maven { url = 'https://raw.githubusercontent.com/imndllnuri/easy-sort-api/main/maven' }
}

dependencies {
    // Fabric
    implementation "com.easysort:easy-sort-fabric:1.8.0-beta.2"
    // NeoForge
    implementation "com.easysort:easy-sort-neoforge:1.8.0-beta.2"
}
```

The jar is a full Easy Sort mod, so in a development game your add-on runs together with Easy Sort. For players, Easy Sort is a separate mod that your add-on depends on.

## Versions

| Version | Notes |
|---|---|
| 1.8.0-beta.2 | First version with the API (beta: it can still change) |

The `maven/` folder is written by `scripts/publish-api.sh` in the Easy Sort repository. Do not edit it by hand.
