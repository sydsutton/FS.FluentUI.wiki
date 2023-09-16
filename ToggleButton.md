```
Fui.toggleButton [
    toggleButton.icon (Fui.icon.toggleLeftFilled [])
    toggleButton.iconPosition.before'
    toggleButton.checked' isChecked
    toggleButton.onClick (fun _ -> setIsChecked (isChecked |> not))
    toggleButton.text "Toggle"
]
```