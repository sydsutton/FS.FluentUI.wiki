```fsharp
Fui.toggleButton [
    toggleButton.icon (Fui.icon.toggleLeftFilled [])
    toggleButton.iconPosition.before'
    toggleButton.checked' true
    toggleButton.onClick (fun _ -> printfn "Toggled")
    toggleButton.text "Toggle"
]
```