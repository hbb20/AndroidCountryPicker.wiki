Designers are creative creatures and may come up with innovative designs. Android Country Picker provides flexibility to design your own UI and then power it though Android Country Picker to make it your Custom Country Picker View.

### Prepare your custom and innovative UI
1. Add a container viewGroup (ConstraintLayout/RelativeLayout/LinearLayout etc) which will be your Custom Country Picker View
2. Add a TextView to show country Info
3. Add optional view for flag (add if you plan to show a flag)
   - ImageView for Flag (for custom flag provider)
   - TextView for Emoji Flag (for default emoji flag provider)

For example, here is a custom layout:
- Preview
- <img height=200 src="https://user-images.githubusercontent.com/4918760/90847224-463f3a80-e327-11ea-9597-f57f88b25155.png"/>

```xml

   <androidx.constraintlayout.widget.ConstraintLayout
        android:id="@+id/customCountryPickerViewContainer"
        android:layout_width="wrap_content"
        android:layout_height="wrap_content"
        android:foreground="?attr/selectableItemBackground"
        android:padding="@dimen/grid_2x">

        <TextView
            android:id="@+id/tvSelectedCountryEmojiFlag"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="@android:color/black"
            android:textSize="40sp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toTopOf="parent"
            tools:text="🇦🇩" />

        <TextView
            android:id="@+id/tvSelectedCountry"
            android:layout_width="wrap_content"
            android:layout_height="wrap_content"
            android:textColor="@android:color/black"
            android:textSize="20sp"
            app:layout_constraintEnd_toEndOf="parent"
            app:layout_constraintStart_toStartOf="parent"
            app:layout_constraintTop_toBottomOf="@id/tvSelectedCountryEmojiFlag"
            tools:text="Andorra" />
    </androidx.constraintlayout.widget.ConstraintLayout>

```