Country picker (CP) view is an easy way to integrate country picker in your project.

Here is the simplest XML
```xml
    <com.hbb20.CountryPickerView
        android:id="@+id/countryPicker"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

```

### Available XML Configuration

```xml
    <com.hbb20.CountryPickerView
        android:id="@+id/countryPicker"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        app:cp_initialSelectionMode="empty/specificCountry/autoDetectCounty"
        app:cp_initialSpecificCountry="alpha2/alpha3"
        app:cp_autoDetectSources="LOCALE_NETWORK_SIM"
        app:cpDialog_allowClearSelection="true/false"
        app:cpDialog_allowSearch="true/false"
        app:cpDialog_showFullScreen="true/false"
        app:cpDialog_showTitle="true/false"
        app:cpList_preferredCountryCodes="comma separated alpha2/alpha3"
     />
```

### CPViewConfig [Source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPViewConfig.kt)

**initialSelection**
- Initial selection value can be `EmptySelection`, `AutoDetectCountry()`, `SpecificCountry(alphaCode)`
- `XML` Add following attributes to configure initial selection
     1. **Empty (empty selection)** - _Default_
        - Add following ```app:cp_initialSelectionMode="empty"``` to XML
        - <img height="150" src="https://user-images.githubusercontent.com/4918760/90839648-433b4e80-e315-11ea-977f-c624e34b781c.png">
        - Initial selected country will be `null` and place holder text will be shown 
        - To override this placeholder text, add a string resource with name=`cp_selection_placeholder` (_Default value = "Country"_) 
        - <img height="150" src="https://user-images.githubusercontent.com/4918760/90839656-49312f80-e315-11ea-9d71-4ebdfde720c4.png">
     2. **AutoDetect (Detect country)**
        - Add following ```app:cp_initialSelectionMode="autoDetectCounty"``` to XML
        - CP can detect country using SIM / NETWORK / LOCALE.
        - Default order for detection is SIM_NETWORK_LOCALE (Means first it will try to detect country using SIM. If it fails, then try from NETWORK. If it fails, then try from LOCALE.)
        - <img height="150" src="https://user-images.githubusercontent.com/4918760/90839634-3b7baa00-e315-11ea-9c24-f654088ba03f.png">
        - Detection source order can be changed using `app:cp_autoDetectSources="SIM_ONLY"` (Any combination can be selected)
     3. **Specific Country (A particular country)**
        - If you want to set a specific country initially then add following
           ```
               app:cp_initialSelectionMode="specificCountry"
               app:cp_initialSpecificCountry="IN"
           ``` 
          XML that will set the initial mode and specify alpha2 / alpha3 code of the country
        - <img height="150" src="https://user-images.githubusercontent.com/4918760/90839843-b93fb580-e315-11ea-9e87-6bf97bd269eb.png">

**viewTextGenerator**
- Lambda that takes `CPCountry` in and returns a `String` to show on CountryPickerView
- By default it returns `cpCountry.name`

**cpFlagProvider**
- This is the flag provider for country. If you want to use custom flag images, pass your customFlagProvider (extended from `CPFlagImageProvider`) for this property
- `DefaultEmojiFlagProvider` is the default flag provider.
- Flag is hidden when `flagProvider = null`

### How to configure view/dialog/country list programmatically

```kotlin
private fun setupCountryPickerView() {
        val countryPicker = findViewById<CountryPickerView>(R.id.countryPicker)

        // Modify CPViewConfig if you need. Access cpViewConfig through `cpViewHelper`
        countryPicker.cpViewHelper.cpViewConfig.viewTextGenerator = { cpCountry: CPCountry ->
            "${cpCountry.name} (${cpCountry.alpha2})"
        }
        // make sure to refresh view once view configuration is changed
        countryPicker.cpViewHelper.refreshView()

        // Modify CPDialogConfig if you need. Access cpDialogConfig through `countryPicker.cpViewHelper`
        // countryPicker.cpViewHelper.cpDialogConfig.

        // Modify CPListConfig if you need. Access cpListConfig through `countryPicker.cpViewHelper`
        // countryPicker.cpViewHelper.cpListConfig.

        // Modify CPRowConfig if you need. Access cpRowConfig through `countryPicker.cpViewHelper`
        // countryPicker.cpViewHelper.cpRowConfig.
    }
```
### Listen to country selection
1. Listen through `LiveData`

    ```kotlin
     countryPickerView.cpViewHelper.selectedCountry.observe(
            lifecycleOwner,
            Observer { selectedCountry: CPCountry? ->
                // your code to handle selected country
            }
      )
    ```

2. Listen through `callback`
   ```kotlin
   cpViewHelper.onCountryChangedListener = { selectedCountry: CPCountry? ->
      // your code to handle selected country
   }

    ```
### Child views of Country Picker View
- Access child views to modify them for your needs
<img height=300 src="https://user-images.githubusercontent.com/4918760/90842502-aed4ea00-e31c-11ea-9021-a4575bf368b6.png"/>

- Country Info TextView : `countryPickerView.tvCountryInfo`
- Dropdown ImageView : `countyPickerView.imgDropDownIcon`
- Emoji Flag TextView (For Emoji Flags): `countyPickerView.tvEmojiFlag`
- Flag ImageView (For Flag Images): `countyPickerView.imgFlag`