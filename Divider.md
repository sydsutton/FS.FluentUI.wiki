![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/696f6bdc-5a24-4af3-a4f1-3b81d49e8b6e)

```fsharp
let divider =
    Fui.divider [
        divider.vertical false
        divider.appearance.brand
        divider.style [ style.width 500 ]
        divider.text "Divider"
    ]
```