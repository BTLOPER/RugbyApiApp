# Dark Mode - Usage Examples

## For End Users

### How to Toggle Dark Mode

1. **Open Settings Tab**
   - Click the "⚙️ Settings" tab at the top

2. **Find Appearance Group**
   - Look for the "Appearance" section at the top

3. **Toggle Dark Mode**
   - Click the "Off/On" switch to toggle between light and dark modes
   - The change applies immediately across the entire application

4. **Persistence**
   - Your preference is automatically saved
   - When you restart the application, it remembers your choice

## For Developers

### Accessing the ThemeManager

From any ViewModel:

```csharp
public class MyViewModel : BaseViewModel
{
    private ThemeManager _themeManager;
    
    public MyViewModel(ThemeManager themeManager)
    {
        _themeManager = themeManager;
    }
    
    // Check current theme
    if (_themeManager.IsDarkMode)
    {
        // Dark mode is active
    }
}
```

### Using Theme Resources in XAML

Use `DynamicResource` instead of `StaticResource` for theme-aware elements:

```xaml
<!-- ✅ CORRECT - Uses DynamicResource for theme switching -->
<TextBlock Foreground="{DynamicResource TextBrush}" Text="Hello"/>
<Button Background="{DynamicResource PrimaryBrush}" Content="Click Me"/>

<!-- ❌ INCORRECT - StaticResource won't update on theme change -->
<TextBlock Foreground="{StaticResource TextBrush}" Text="Hello"/>
```

### Binding to Dark Mode State

In XAML:

```xaml
<!-- Bind to IsDarkMode property -->
<TextBlock Text="{Binding IsDarkMode, StringFormat='Dark Mode: {0}'}" />

<!-- Conditional visibility based on theme -->
<Rectangle Fill="{DynamicResource SurfaceBrush}" 
           Visibility="{Binding IsDarkMode, Converter={StaticResource BoolToVisibilityConverter}}" />
```

### Adding Theme-Aware Colors

Define custom colors that respect the theme:

```xaml
<!-- In LightTheme.xaml -->
<Color x:Key="CustomColor">#LIGHT_COLOR_HEX</Color>

<!-- In DarkTheme.xaml -->
<Color x:Key="CustomColor">#DARK_COLOR_HEX</Color>

<!-- Use with DynamicResource in styles -->
<Style TargetType="Button">
    <Setter Property="Background" Value="{DynamicResource CustomColor}"/>
</Style>
```

### Creating Theme-Aware Custom Controls

Example custom control that responds to theme changes:

```csharp
public class ThemedPanel : Panel
{
    public ThemedPanel()
    {
        // Use DynamicResource for brushes that change with theme
        this.Background = (Brush)this.FindResource("SurfaceBrush");
    }
    
    protected override void OnRender(DrawingContext drawingContext)
    {
        base.OnRender(drawingContext);
        
        // Background will automatically update when theme changes
        // thanks to DynamicResource binding
    }
}
```

### Responding to Theme Changes

Subscribe to ThemeManager changes:

```csharp
_themeManager.PropertyChanged += (s, e) =>
{
    if (e.PropertyName == nameof(ThemeManager.IsDarkMode))
    {
        // Theme has changed
        OnThemeChanged(_themeManager.IsDarkMode);
    }
};

private void OnThemeChanged(bool isDarkMode)
{
    // Perform any custom theme-related logic
    System.Diagnostics.Debug.WriteLine($"Theme changed to: {(isDarkMode ? "Dark" : "Light")}");
}
```

## Color Reference

### Common Resources Available

All of these resources automatically switch colors based on theme:

**Text Colors:**
- `TextBrush` - Primary text color
- `TextSecondaryBrush` - Secondary/dimmed text
- `HeadingBrush` - For headings (defined in styles)
- `SubHeadingBrush` - For subheadings (defined in styles)

**UI Colors:**
- `BackgroundBrush` - Main background
- `SurfaceBrush` - Container/card backgrounds
- `BorderBrush` - Borders and dividers

**Action Colors:**
- `PrimaryBrush` - Primary actions/buttons
- `PrimaryDarkBrush` - Primary hover state
- `SecondaryBrush` - Secondary actions
- `AccentBrush` - Highlights/accents
- `SuccessBrush` - Success messages
- `DangerBrush` - Error/danger messages

**Special Colors:**
- `GoldStarBrush` - Filled rating stars
- `DeadStarBrush` - Empty rating stars

### Example: Using Theme Colors

```xaml
<!-- Light background with dark text -->
<Border Background="{DynamicResource BackgroundBrush}">
    <TextBlock Foreground="{DynamicResource TextBrush}" Text="Hello World"/>
</Border>

<!-- Accent highlight -->
<Rectangle Fill="{DynamicResource AccentBrush}" Width="50" Height="50"/>

<!-- Success message -->
<TextBlock Foreground="{DynamicResource SuccessBrush}" Text="✅ Operation successful"/>

<!-- Error message -->
<TextBlock Foreground="{DynamicResource DangerBrush}" Text="❌ Operation failed"/>
```

## Troubleshooting

### Issue: Changes Don't Apply Immediately

**Cause**: Using `StaticResource` instead of `DynamicResource`

**Solution**: Replace all `{StaticResource ColorName}` with `{DynamicResource ColorName}` for theme-dependent colors

### Issue: Colors Look Wrong in Dark Mode

**Cause**: Color contrast ratios don't meet WCAG standards

**Solution**: Update colors in `DarkTheme.xaml` to ensure sufficient contrast:
- Light text: minimum #F1F5F9 (98% lightness)
- Dark backgrounds: maximum #1E293B (10% lightness)

### Issue: Theme Preference Not Saved

**Cause**: Cannot write to `%APPDATA%/RugbyApiApp/` folder

**Solution**: Verify folder permissions and disk space

### Issue: Theme Changes Cause Flickering

**Cause**: Too many visual updates happening simultaneously

**Solution**: The implementation uses resource dictionary swapping which is optimized to minimize flickering. If you see flickering, check that all relevant brushes are using DynamicResource.

## Performance Considerations

### Optimal Resource Usage

```xaml
<!-- ✅ GOOD - Reuses existing resource -->
<Button Background="{DynamicResource PrimaryBrush}"/>

<!-- ❌ BAD - Creates new brush for each element -->
<Button Background="#{DynamicResource PrimaryColor}"/>
```

### Reducing Binding Overhead

For frequently-updated UI:

```xaml
<!-- ✅ GOOD - Single binding -->
<TextBlock Foreground="{DynamicResource TextBrush}"/>

<!-- ❌ BAD - Unnecessary conversion -->
<TextBlock Foreground="{DynamicResource TextColor, Converter=...}"/>
```

## Migration Guide

### Converting Existing Controls to Support Themes

**Before:**
```xaml
<Button Background="Blue" Foreground="White"/>
```

**After:**
```xaml
<Button Background="{DynamicResource PrimaryBrush}" Foreground="White"/>
```

**Steps:**
1. Identify which colors should theme-aware
2. Replace hardcoded colors with appropriate resource names
3. Ensure resource exists in both theme files
4. Use `DynamicResource` binding

## Best Practices

1. **Always use DynamicResource for theme colors**
   ```xaml
   <!-- Good -->
   <TextBlock Foreground="{DynamicResource TextBrush}"/>
   ```

2. **Define colors in theme files, not in styles**
   ```xaml
   <!-- Define in LightTheme.xaml and DarkTheme.xaml -->
   <Color x:Key="MyCustomColor">#XXXXXX</Color>
   ```

3. **Use semantic color names**
   ```xaml
   <!-- Good -->
   <Setter Property="Foreground" Value="{DynamicResource TextBrush}"/>
   
   <!-- Bad -->
   <Setter Property="Foreground" Value="{DynamicResource Black}"/>
   ```

4. **Test both themes during development**
   - Make changes
   - Toggle to light mode, verify visuals
   - Toggle to dark mode, verify visuals

5. **Check contrast ratios**
   - Use WCAG contrast ratio checker
   - Aim for AAA (7:1) for readability
   - Minimum AA (4.5:1) for accessibility

