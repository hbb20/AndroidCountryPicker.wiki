## Why additional work?
When png flags are packed with library, it increases library size and eventually it increases your project size (even for project that does not want to use those flags). To avoid this, `Country Picker` library packs only text based Emoji flags by default. You can change flags by providing a `FlagPack`. This FlagPack can be a **custom** one OR one of the **library provided** FlagPacks.

## Add library provided flag packs
1. Choose which FlagPack you would like to use. As of now, library provides following flag packs.
  - **a. FlagPack1**
    - `implementation("com.hbb20:android-country-picker-flagpack1:X.Y.Z")` 
    - [![Add](https://maven-badges.herokuapp.com/maven-central/com.hbb20/android-country-picker-flagpack1/badge.svg?style={style}) ](https://github.com/hbb20/AndroidCountryPicker/blob/develop/CHANGELOG.md)
    - <img width="681" alt="image" src="https://user-images.githubusercontent.com/4918760/129483374-52db713b-e8e1-4ec6-a653-56027d506192.png">

