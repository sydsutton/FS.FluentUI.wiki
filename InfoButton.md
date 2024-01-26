![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/9c8c885e-a1a9-4442-9f8d-9956b0035170)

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
             popover.onOpenChange (fun (d: OpenProp) -> printfn $"popover open {d.``open``}")
        ]
    ]
```