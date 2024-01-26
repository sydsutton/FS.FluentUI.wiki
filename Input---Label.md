![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/5b5f497d-4d2b-4b91-a421-0aab4e0f6fe9)

```fsharp
open FS.FluentUI.V8toV9

Fui.stack [
    stack.horizontal false
    stack.children [
        Fui.label [
            label.htmlFor "emailId"
            label.text "Email input"
            label.required true
        ]
        Fui.input [
            input.type'.email
            input.id "emailId"
            input.value "lol@lol.com"
            input.onChange (fun (v: ValueProp<string>) -> printfn "%s" v.value)
            input.contentBefore (
                Fui.icon.albumAddFilled []
            )
            input.contentAfter (
                Fui.icon.airplaneRegular []
            )
            input.size.large
            input.appearance.outline
        ]
    ]
]
```