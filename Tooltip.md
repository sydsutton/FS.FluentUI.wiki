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