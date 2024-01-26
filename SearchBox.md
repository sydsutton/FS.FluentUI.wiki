![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/ec71e9d1-6f7f-4eac-bee0-e0cdc4ff95da)

```fsharp
[<ReactComponent>]
let SearchBoxTest() =
    let value, setValue = React.useState ("initial value")
    let valid, setValid = React.useState true
    
    Fui.field [
        field.label "Controlled SearchBox limiting the value to 20 characters"
        if valid then field.validationState.none else field.validationState.warning
        field.validationMessage (if valid then "" else "Input is limited to 20 characters.")
        field.children (
            Fui.searchBox [
                searchBox.value value
                searchBox.contentBefore (
                    Fui.icon.searchInfoFilled [
                        icon.onClick (fun _ -> printfn "Search clicked")
                    ]
                )
                searchBox.onChange (fun (v: ValueProp<string>) ->
                    if v.value.Length <= 20 then
                        setValue v.value
                        setValid true
                    else
                        setValid false
                )
            ]
        )
    ]

```