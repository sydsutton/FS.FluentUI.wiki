```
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
```