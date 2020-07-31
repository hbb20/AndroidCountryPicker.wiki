Country Row is the country item that you see inside the recycler view / list. It can be customized using `CPRowConfig` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPRowConfig.kt)). Since it's embeded part of the recycler view, `CPRecyclerViewHelper` [todo: add link] will take in an instance of `CPRowConfig`.

  <img width="400" src="https://user-images.githubusercontent.com/4918760/88459556-91168100-ce53-11ea-9ba3-17b4852ee8a0.png"> 
  <img width="400" src="https://user-images.githubusercontent.com/4918760/88459601-d6d34980-ce53-11ea-9820-08b12fd08775.png">
  <img width="400" src="https://user-images.githubusercontent.com/4918760/88459737-ce2f4300-ce54-11ea-96df-2da092bcce5a.png">


## Configuration - `CPListConfig` [source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPRowConfig.kt)

### Flag
- By default, country's emoji flag is loaded
- How to provide custom flag images?
  - Add flags as your drawable resources
  - Create a class `CustomFlagImageProvider` that extends `CPFlagImageProvider`([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/CPFlagProvider.kt#L11]))
  - Provide an instance of `CustomFlagImageProvider` to CPRowConfig through extension functions [todo: add link] or `CPRecyclerViewHelper` [todo: add link].

### Primary Text
- By default, country's name is set as primary text.
- How to provide custom primary text?
  - `CPRowConfig` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPRowConfig.kt)) takes an lambda `primaryTextGenerator` which is responsible for generating primary text using `CPCountry` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt)).
  - Check [source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt) of `CPCountry` to find all the properties that you can use to generate this.
- Example
   - <img width=300 src="https://user-images.githubusercontent.com/4918760/88460425-662f2b80-ce59-11ea-91ac-702d6d570959.png">
   - To add alpha3 code at end of the name do following:
     ```kotlin
      val primaryTextGenerator = { cpCountry: CPCountry -> 
            "${cpCountry.name} (${cpCountry.alpha3})"
        }
- Provide `primaryTextGenerator` to CPRowConfig through extension functions [todo: add link] or `CPRecyclerViewHelper` [todo: add link].

### Secondary Text
- By default, secondary text is `null` (that's why hidden)
- How to provide custom secondary text?
  - `CPRowConfig` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPRowConfig.kt)) takes an lambda `secondaryTextGenerator` which is responsible for generating secondary text using `CPCountry` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt)).
  - Check [source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt) of `CPCountry` to find all the properties that you can use to generate this.
- Example
   - <img width=300 src="https://user-images.githubusercontent.com/4918760/88460633-c5da0680-ce5a-11ea-9cbc-f56ef18885a6.png">
   - To add country's capital as secondary text do following:
     ```kotlin
      val secondaryTextGenerator = { cpCountry: CPCountry ->
            cpCountry.capitalEnglishName
        }
- Provide `secondaryTextGenerator` to CPRowConfig through extension functions [todo: add link] or `CPRecyclerViewHelper` [todo: add link].

### Highlighted Text
- By default, highlighted text is `null` (that's why hidden)
- How to provide custom highlighted text?
  - `CPRowConfig` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPRowConfig.kt)) takes an lambda `highlightedTextGenerator` which is responsible for generating secondary text using `CPCountry` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt)).
  - Check [source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/models/CPCountry.kt) of `CPCountry` to find all the properties that you can use to generate this.
- Example
   - <img width=300 src="https://user-images.githubusercontent.com/4918760/88460803-1867f280-ce5c-11ea-9dd7-04492deee548.png">
   - To add phone code as highlighted text do following:
     ```kotlin
      val highlightedTextGenerator = { cpCountry: CPCountry ->
            "+${cpCountry.phoneCode}"
        }
- Provide `highlightedTextGenerator` to CPRowConfig through extension functions [todo: add link] or `CPRecyclerViewHelper` [todo: add link].


