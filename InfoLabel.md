```fsharp
open FS.FluentUI.V8toV9

let infoLabelTest =
    Fui.stack [
        stack.horizontal false
        stack.children [
            Fui.field [
                field.label (
                    Fui.infoLabel [
                        infoLabel.info "Example info"
                        infoLabel.text "Field with info label"
                        infoLabel.weight.semibold
                    ]
                )
                field.children (
                    Fui.input []
                )
            ]
        ]
    ]
```