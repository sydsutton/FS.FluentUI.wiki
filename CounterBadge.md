```fsharp
let counterBadges =
    Html.div [
        Fui.counterBadge [
            counterBadge.count 5
            counterBadge.appearance.filled
            counterBadge.color.brand
        ]
        Fui.counterBadge [
            counterBadge.count 5
            counterBadge.appearance.filled
            counterBadge.color.danger
        ]
        Fui.counterBadge [
            counterBadge.count 5
            counterBadge.appearance.ghost
            counterBadge.color.important
        ]
        Fui.counterBadge [
            counterBadge.count 5
            counterBadge.appearance.filled
            counterBadge.color.informative
        ]
        Fui.counterBadge [
            counterBadge.count 0
            counterBadge.dot true
        ]
    ]
```