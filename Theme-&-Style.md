```xml
<!-- colors.xml Theme & Accent -->
<color name="primary-color-dark">#388E3C</color>
<color name="primary-color">#4CAF50</color>
<color name="primary-color-light">#C8E6C9</color>
<color name="primary-color-text">#212121</color>
<color name="accent-color">#CDDC39</color>

<!-- style.xml apprime main theme -->
<style name="AppTheme.Original" parent="android:Theme.Material">
    <item name="android:colorPrimary">@color/primary-color</item>
    <item name="android:colorPrimaryDark">@color/primary_color_dark</item>
    <item name="android:navigationBarColor">@color/primary-color</item>
    <item name="android:windowBackground">@color/primary-color-light</item>
    <item name="android:textColorPrimary">@color/primary-color-text</item>
    <item name="android:colorAccent">@color/accent-color</item>
</style>
```