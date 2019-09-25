**Android Country Picker** started with the data from **[Country Code Picker](https://github.com/hbb20/CountryCodePickerProject)**. Some of the translations were translated manually by native speaker and others were translated with some tool like Google Translator which is not always accurate. Unfortunately, we do not have any translation verification tracker for Country Code Picker. In order to make  *Android Country Picker* more reliable, we added translation verification tags with this repo.

 <img src="https://user-images.githubusercontent.com/4918760/65563855-34cb9380-df08-11e9-9e8e-9a6bcfa09af8.png" height="200">

### Interested in translation contributions?
If you feel good about open source contribution and want to continually contribute to *Android Country Picker* with translations, please become [Continuous Contributor](https://github.com/hbb20/AndroidCountryPicker/wiki/Continuous-Contributor-(Translation)).


Here is how you can correct and verify translations.
1. Clone Project
    - Continuous Contributor [(see how to become one?)](https://github.com/hbb20/AndroidCountryPicker/wiki/Continuous-Contributor-(Translation)) 
        - Since you have write access, [clone](https://help.github.com/en/articles/cloning-a-repository) the [Android Country Picker](https://github.com/hbb20/AndroidCountryPicker).
    - One time contributors:
        - [Fork](https://help.github.com/en/articles/fork-a-repo) the [Android Country Picker](https://github.com/hbb20/AndroidCountryPicker).
        - [Clone](https://help.github.com/en/articles/cloning-a-repository) the forked project.
2. Open in Android Studio and sync
3. Create working branch
    - Make sure you are on _develop_ branch and have pulled the latest code.
    - [Create new branch](https://help.github.com/en/desktop/contributing-to-projects/creating-a-branch-for-your-work) with name that indicates _translation improvement_ and _your language_ i.e. "english_verification". 
    - Switch to your newly created branch.
4. See how many translations need verification
    - Run the project
    - In debug mode, it will automatically launch `TestActivity`.
    - In this screen, it will show issues (including missing translations) grouped by file.
    - Locate your language file name in the list and check.
    - For example,
      - <img src="https://user-images.githubusercontent.com/4918760/65560804-4bb8b880-defd-11e9-8f59-69ea1a9f43e5.png" width="300">
      - File for english has no problem
      - Dutch and Farsi need translation verifications.
4. Find your language file
    - Translation files placed under `countrypicker/src/main/res/raw` folder. Check [📂 in repo](https://github.com/hbb20/AndroidCountryPicker/tree/develop/countrypicker/src/main/res/raw).
    - Open file with name `cp_<language>.xml`. e.g `cp_dutch.xml` for dutch translations.
5. Find unverified translations
    - Find entries with `verified="N"` are unverified.
6. Verify Translations
    - Correct exiting translation. (Of course do nothing if it's already a correct translation)
    - Change translation status from **N** to **Y**. (``verified="Y"``). 
        - This means you verify that, given translation is valid.
    - Repeat for all unverified entries.
7. Check
    - Re-run the project
    - After verifying all the translations, you should see green check with your file name.
    - For example,
      - After verifying all `Dutch` translations, status of `cp_dutch.xml` will turn green.
      - <img src="https://user-images.githubusercontent.com/4918760/65561138-9555d300-defe-11e9-8ba7-7bcfb04d4dfd.png" width="300">
8. Create a Pull Request to `develop` branch of `hbb20/AndroidCountryPicker` repository.
