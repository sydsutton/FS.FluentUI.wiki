![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/5754dba9-7b3e-4739-b53c-0a42ef6c69b8)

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