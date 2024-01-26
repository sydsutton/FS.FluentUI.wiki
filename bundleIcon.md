You can use the `bundleIcon` method to bundle a filled and unfilled version of an icon which will combine them into one icon.

❌ `let AddIcon = Fui.bundleIcon(Fui.icon.addCircleFilled [], Fui.icon.addCircleRegular [])`

✅ `let AddIcon = Fui.bundleIcon(bundleIcon.addCircleFilled, bundleIcon.addCircleRegular)`

In the following example, the icons are toggled depending on if the button isChecked. Some components will toggle between the two icons on-hover, on-click, or not at all. Please see Microsoft's documentation for more examples.

![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/48f8a06b-82d7-4afc-99b0-5fc0f6811c08)
![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/a3dc978c-1630-407a-9c97-94c8a5a83eb8)

```fsharp
[<ReactComponent>]
let ToggleButton () =
    let isChecked, setIsChecked = React.useState true

    let CheckedIcon = Fui.bundleIcon(bundleIcon.checkbox1Filled, bundleIcon.checkbox1Regular)

    Fui.toggleButton [
        toggleButton.icon (CheckedIcon [ icon.style [ style.color.green ] ])
        toggleButton.checked' isChecked
        toggleButton.onClick (fun _ -> setIsChecked (isChecked |> not))
        toggleButton.text "Button Text"
    ]
```