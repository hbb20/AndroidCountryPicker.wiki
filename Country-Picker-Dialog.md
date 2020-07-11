For some reason, if you don't want to use default [Country Picker View](https://github.com/hbb20/AndroidCountryPicker/wiki/Country-Picker-View) and want to launch dialog on your own. You can use extension function to launch the dialog.

1. Default dialog:
    ```kotlin
         context.launchCountryPickerDialog { selectedCountry ->
             // todo: you code based on selected country
         }
     ```
    - <img width="200" src="https://user-images.githubusercontent.com/4918760/85957583-cbbbf500-b94b-11ea-88ba-ff693083a598.png">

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