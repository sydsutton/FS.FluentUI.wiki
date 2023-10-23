```fsharp
[<ReactComponent>]
let InfoButtonTest() =
    let infobuttonInfoId = Fui.useId(Some "infobuton__info", None)

    Fui.infoButton [
        infoButton.size.large
        infoButton.info [
             popoverSurface.id infobuttonInfoId
             popoverSurface.text "This is example information for an InfoButton."
        ]
        infoButton.popover [
             popover.onOpenChange (fun (d: OpenProp) -> printfn $"popover open? {d.``open``})
        ]
    ]
```