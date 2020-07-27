For some reason, if you don't want to use default [Country Picker View](https://github.com/hbb20/AndroidCountryPicker/wiki/Country-Picker-View) and want to launch dialog on your own. You can use extension function to launch the dialog.

<img height=400 src="https://user-images.githubusercontent.com/4918760/88497262-177ab200-cf7d-11ea-8f8f-a193dc2d144f.png"/>
<img height=400 src="https://user-images.githubusercontent.com/4918760/88497890-e0a59b80-cf7e-11ea-9c67-c84b0fd2ecc7.png"/>
<img height=400 src="https://user-images.githubusercontent.com/4918760/88498114-7f31fc80-cf7f-11ea-86fc-ef100e27031c.png"/>

1. ### Launch using Extension function ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/dialog/CPDialogExtension.kt))
With Kotlin in action, you can launch dialog using,
```kotlin
   context.launchCountryPickerDialog { selectedCountry: CPCountry? ->
      // your code to handle selected country
   }
```

<img height=600 src="https://user-images.githubusercontent.com/4918760/88499407-f4530100-cf82-11ea-9298-ac1e6bb5b2d0.png"/>




- <img width="200" src="https://user-images.githubusercontent.com/4918760/87219058-700f4580-c315-11ea-96a5-fed0688734ef.png">

    - All these extension function parameters sets attribute of CPDialogConfig (TODO: Add lint), CPListConfig (TODO: Add link) and CPRowConfig (TODO: Add link)
    - Read more about:
        - [customMasterCountries](TODO: add link)
        - [customExcludedCountries](TODO: add link)
        - [countryFileReader](TODO: add link)
        - [useCache](TODO: add link)
        - [customDataStoreModifier](TODO: add link)
        - [CPFlagProvider](TODO: add link)
        - [mainTextGenerator](TODO: add link)
        - [secondaryTextGenerator](TODO: add link)
        - [highlightedTextGenerator](TODO: add link)
        - [preferredCountryCodes](TODO: add link)
        - [dialogViewIds](TODO: add link)
        - [allowSearch](TODO: add link)
        - [allowClearSelection](TODO: add link)
        - [showTitle](TODO: add link)
        - [showFullScreen](TODO: add link)