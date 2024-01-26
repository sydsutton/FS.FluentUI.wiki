![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/7edda95d-159e-4c82-bcab-970ba4c946ef)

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