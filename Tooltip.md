![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/66529780-021f-41f3-b0e3-1d22996f20db)

```fsharp
let tooltip =
    Fui.tooltip [
        tooltip.withArrow true
        tooltip.content (
            Fui.text "Example tooltip"
        )
        tooltip.relationship.label
        tooltip.children (
            Fui.button [
                button.size.large
                button.icon (
                    Fui.icon.slideTextRegular []
                )
            ]
        )
    ]
```