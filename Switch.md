![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/f3a78650-1368-4742-b85b-ecdd72e82a46)

```fsharp
[<ReactComponent>]
let SwitchTest() =
    let checked', setChecked = React.useState false

    Fui.switch [
        switch.checked' checked'
        switch.label (if checked' then "With label above and checked" else "With label above and unchecked")
        switch.labelPosition.above
        switch.onChange (fun (d: SwitchOnChangeData) -> setChecked d.``checked``)
    ]
```