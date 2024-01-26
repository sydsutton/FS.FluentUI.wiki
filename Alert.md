![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/f93867ae-340d-430a-b72d-bc7858c9a023)

```fsharp
open FS.FluentUI.V8toV9

let alertTest =
    Fui.stack [
        stack.horizontal false
        stack.tokens [ stack.tokens.childrenGap 8 ]
        stack.children [
            Fui.alert [
                alert.appearance.inverted
                alert.intent.success
                alert.action "Undo"
            ]
            Fui.alert [
                alert.appearance.primary
                alert.intent.warning
                alert.icon [
                    prop.className "testing classname"
                ]
            ]
            Fui.alert [
                alert.appearance.primary
                alert.intent.error
                alert.action [
                    button.appearance.primary
                    button.text "Review"
                    button.icon (Fui.icon.addRegular [ icon.primaryFill "orange" ])
                ]
            ]
        ]
    ]
```