![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/bfe79a8c-a1d2-4b80-9a0d-67749304ebd0)

```fsharp
Fui.menuButton [
    menuButton.icon (Fui.icon.calendar3DayFilled [])
    menuButton.onClick (fun _ -> printfn "menuButton clicked")
    menuButton.shape.square
    menuButton.menuIcon (Fui.icon.arrowUpFilled [])
    menuButton.appearance.secondary
    menuButton.size.small
    menuButton.text "This is a menu button"
]
```
