![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/4032a6da-6485-43b7-a318-5136a7db8b1c)

```fsharp
Fui.toggleButton [
    toggleButton.icon (Fui.icon.toggleLeftFilled [])
    toggleButton.iconPosition.before'
    toggleButton.checked' true
    toggleButton.onClick (fun _ -> printfn "Toggled")
    toggleButton.text "Toggle"
]
```
