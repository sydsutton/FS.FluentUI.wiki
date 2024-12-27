![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/b4b8f049-a35d-407a-a770-129eb6558763)

```fsharp
Fui.icon.zoomFitFilled [
    icon.size.``48``
    icon.primaryFill Theme.tokens.colorNeutralForeground2BrandPressed
]
```

**Advanced Usage**

You can use `Fui.icon.import` import a specific FluentUI Icon by name. This is useful when there's an Icon that _**is**_ in the TS docs but _**is not yet**_ in FS.FluentUI.

```fsharp
checkbox.indicator (Fui.icon.import "AlignStartHorizontalRegular" [])
```
Please see <link>https://react.fluentui.dev/?path=/docs/icons-catalog--docs</link> for all FluentUI icons.<br/>
***WARNING**: Mispelling the iconName or passing an iconName that doesn't exist in the library will cause a runtime error.*