![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/6fa4a843-b53d-439a-a681-9f78b75d7fea)

```fsharp
Fui.button [
    button.text "Testing"
    button.icon (
        Fui.icon.accessTimeFilled [
            icon.primaryFill "orange"
        ]
    )
    button.appearance.primary
    button.size.large
    button.iconPosition.after
    button.shape.circular
    button.onClick (fun (_: MouseEvent) -> printfn "hello")
]
```
