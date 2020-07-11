For some reason, if you don't want to use default [Country Picker View](https://github.com/hbb20/AndroidCountryPicker/wiki/Country-Picker-View) and want to launch dialog on your own. You can use extension function to launch the dialog.

1. Default dialog:
    ```kotlin
         context.launchCountryPickerDialog { selectedCountry ->
             // todo: you code based on selected country
         }
     ```
    - <img width="200" src="https://user-images.githubusercontent.com/4918760/87219146-18250e80-c316-11ea-8beb-fe3ed7367ed8.png">

2. Customization:
    ```kotlin

        context.launchCountryPickerDialog(
            customMasterCountries = "IN,AD,GE,CZ,US,GB,AL,NZ",
            customExcludedCountries = "HU,KM",
            countryFileReader = dataFileReader,
            useCache = false,
            customDataStoreModifier = { dataStore -> /*Modify dataStore*/ },
            CPFlagProvider = flagProvider,
            mainTextGenerator = { country -> country.name },
            secondaryTextGenerator = { country -> country.capitalEnglishName },
            highlightedTextGenerator = { country -> country.alpha2 },
            preferredCountryCodes = "GE,CZ",
            dialogViewIds = customDialogViewIds,
            allowSearch = false,
            allowClearSelection = true,
            showTitle = false,
            showFullScreen = true
        ) { selectedCountry ->
            // do something with selected country
        }
    ```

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