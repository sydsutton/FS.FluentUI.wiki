![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/07527f7b-8e01-4ec7-b406-9b21cdd215ce)

```fsharp
[<ReactComponent>]
let TextAreaTest () =
    let value, setValue = React.useState "Not past 20 chars"
    Fui.textArea [
        textArea.size.large
        textArea.onChange (fun (d: ValueProp<string>) -> 
            if d.value.Length <= 20 then 
                setValue d.value 
            else 
                setValue value
        )
        textArea.value value
        textArea.appearance.outline
        textArea.resize.both
    ]

```