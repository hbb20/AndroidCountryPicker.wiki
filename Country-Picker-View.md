Country picker (CP) view is an easy way to integrate country picker in your project.

Here is an simplest XML
```xml
    <com.hbb20.CountryPickerView
        android:id="@+id/countryPicker"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content" />

```



## Configuration:

**1. Initial Selection Mode**
  - There are total 3 initial selection modes
     1. **Empty (empty selection)** - _Default_
        - Add following ```app:cp_initialSelectionMode="empty"``` to XML
        - <img height="50" src="https://user-images.githubusercontent.com/4918760/85956988-c019ff80-b946-11ea-858b-415f794d90da.png">
        - Initial selected country will be `null` and place holder text will be shown 
        - To override this placeholder text, add a string resource with name=`cp_selection_place_holder` (_Default value = "Country"_) 
        - <img height="50" src="https://user-images.githubusercontent.com/4918760/85957053-3fa7ce80-b947-11ea-926a-cd6ef9553c61.png">
     2. **AutoDetect (Detect country)**
        - Add following ```app:cp_initialSelectionMode="autoDetectCounty"``` to XML
        - CP can detect country using SIM / NETWORK / LOCALE.
        - Default order for detection is SIM_NETWORK_LOCALE (Means first it will try to detect country using SIM. If it fails, then try from NETWORK. If it fails, then try from LOCALE.
        - <img height="50" src="https://user-images.githubusercontent.com/4918760/85956811-9b715800-b945-11ea-8dc0-29f3d1144a62.png">
        - Detection source order can be changed using `app:cp_autoDetectSources="SIM_ONLY"` (Any combination can be selected)
        - <img width="300" alt="Screen Shot 2020-06-27 at 17 08 20" src="https://user-images.githubusercontent.com/4918760/85956429-1b49f300-b943-11ea-972d-b5a79ae10aed.png">
     3. **Specific Country (A particular country)**
        - If you want to set a specific country initially then add following
           ```
               app:cp_initialSelectionMode="specificCountry"
               app:cp_initialSpecificCountry="IN"
           ``` 
          XML that will set the initial mode and specify alpha2 / alpha3 code of the country
        - <img height="50" src="https://user-images.githubusercontent.com/4918760/85957334-b34adb00-b949-11ea-8df9-d541d6914004.png">

        



