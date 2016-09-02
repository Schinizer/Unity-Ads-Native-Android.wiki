# Overview
Unity Ads is a monetization tool that allows you to display video trailers of other games to your users, earn money with each view, and reward users with a virtual item. To monetize your users with Unity Ads, the product must be integrated into your game. This document will guide you through that process.

This guide will assume you are using Gradle with Android Studio.

## Prerequisites
* You will first need to download the `.aar` package from [here](https://github.com/Unity-Technologies/unity-ads-android/releases).
* You will need a [proper project set up](https://developer.android.com/studio/projects/create-project.html) before integrating Unity Ads.

## Setup
Add a new module (File -> New -> New Module...) and select `Import .JAR/.AAR Package`, then press next.

Navigate to and select the downloaded `.aar` package. You can keep the `Subproject name` as default or change it. Press finish to import the module.

You will need to add the unity-ads package as a dependency to your application.

To do so, add the following to your `app/build.gradle`
```
compile project(':unity-ads') // If you changed your subproject name, use that name instead
```

And you are done setting up.