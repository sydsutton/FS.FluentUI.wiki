![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/18cbdc90-d3d0-4997-9b4f-f9548083ec48)

```fsharp
    Fui.rating [
        rating.step.``0.5``
        rating.defaultValue 4.5M
        rating.onChange (fun (v: ValueProp<decimal>) -> printfn "value %A" v.value)
        rating.iconFilled (Fui.icon.circleFilled [])
        rating.iconOutline (Fui.icon.circleRegular [])
        rating.size.large
        rating.max 7
        rating.color.marigold
    ]
```