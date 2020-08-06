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

<img width=1000 src="https://user-images.githubusercontent.com/4918760/88499407-f4530100-cf82-11ea-9298-ac1e6bb5b2d0.png"/>

- Read more about [Data Store Configuration](todo: add link)
- Read more about [CP List Configuration](https://github.com/hbb20/AndroidCountryPicker/wiki/Country-List-(RecyclerView)#configuration---cplistconfigsource)
- Read more about [CP Row Configuration](https://github.com/hbb20/AndroidCountryPicker/wiki/Country-Row#configuration---cplistconfig-source)
- Read more about [CP Dialog Configuration](todo: add link) - below

### Configuration - `CPDialogConfig` [source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/config/CPDialogConfig.kt)

#### cpDialogViewIds
- This can be used to apply your custom dialog layout when dialog is launched.
- By default, it uses default `cp_dialog.xml` and it's children views
- To use your custom layout do following
  1. Create a layout file (e.g. `custom_cp_dialog.xml`)
  1. Add following view(s) with custom IDs - _these view IDs will be used later_
     1. RecyclerView
     1. TextView for dialog title _(optional)_
     1. EditText for filter query _(optional)_
     1. ImageView to clear edit text _(optional)_
     1. Button to clear selection _(optional)_
  1. Create instance of `CPDialogViewIds` using these view IDs 
      - ```kotlin
        val cpDialogViewIds = CPDialogViewIds(
            R.layout.id_of_layout_file,
            R.id.id_of_recyclerView,
            R.id.id_of_title_textview, // optional
            R.id.id_of_filter_editText, // optional
            R.id.id_of_clearQuery_imageView, // optional
            R.id.id_of_clearSelection_button // optional
        )
        ```
  1. Provide this `cpDialogViewIds` through extension functions [todo: add link] or `CPDialogHelper` [todo: add link].


#### allowSearch
- Enable / disable search feature
- By default, search is `enabled`
- Options
  - `allowSearch = true` to enable search
  - `allowSearch = false` to disable search
- Provide this through extension functions [todo: add link] or `CPDialogHelper` [todo: add link].

#### allowClearSelection
- Show / hide `Clear Selection` button
- By default, `showTitle = false`
- When user click on `Clear Selection` button, callback will be triggered with `selectedCountry = null`
- Options
  - `allowClearSelection = true` to show `Clear Selection` button
  - `allowClearSelection = false` to hide `Clear Selection` button
- Provide this through extension functions [todo: add link] or `CPDialogHelper` [todo: add link].



#### showTitle
- Show / hide dialog `title`
- By default, `showTitle = true`
- Options
  - `showTitle = true` to show dialog `title`
  - `showTitle = false` to hide dialog `title`
- Provide this through extension functions [todo: add link] or `CPDialogHelper` [todo: add link].

#### showFullScreen
- Show regular size / full size dialog
- By default, `showFullScreen = false`
- Options
  - `showFullScreen = true` to show full screen dialog
  - `showFullScreen = false` to show regular size dialog
- Provide this through extension functions [todo: add link] or `CPDialogHelper` [todo: add link].
- Example:
  - <img height=400 src="https://user-images.githubusercontent.com/4918760/88988726-e8bf4d00-d296-11ea-9c08-f3d9042721f7.png"/>
- Notes
  - Do not use fullScreen if you have small master country list that do not fill entire screen.

### Launch using `CPDialogHelper` ([source](https://github.com/hbb20/AndroidCountryPicker/blob/develop/countrypicker/src/main/java/com/hbb20/countrypicker/dialog/CPDialogHelper.kt))
To launch dialog using Extension function (todo: add link) keeps your code clean. If you want more granular control over instance creation, then you can do following:

```kotlin
        // Check CPDataStoreGenerator for available configuration
        val cpDataStore = CPDataStoreGenerator.generate(context)

        // Check CPListConfig for available configuration
        val cpListConfig = CPListConfig()

        // Check CPRowConfig for available configuration
        val cpRowConfig: CPRowConfig = CPRowConfig()

        // Check CPDialogConfig for available configuration
        val cpDialogConfig: CPDialogConfig = CPDialogConfig()

        // Prepare dialogHelper
        val cpDialogHelper = CPDialogHelper(
            cpDataStore = cpDataStore, // required
            cpListConfig = cpListConfig, // Default: CPListConfig()
            cpRowConfig = cpRowConfig, // Default: CPRowConfig()
            cpDialogConfig = cpDialogConfig // Default: CPDialogConfig()
        ){ selectedCountry: CPCountry? ->
            // required: handle selected country
            // note: this is nullable to support clear selection
        }

        // prepare dialog instance
        val dialog = cpDialogHelper.createDialog(context)
        
        // show dialog
        dialog.show()

```