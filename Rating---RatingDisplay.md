![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/079c6b71-f21d-433f-a883-e7274cc7d514)

```fsharp

let ratingTest =
    Fui.rating [
        rating.step.``0.5``
        rating.defaultValue 4.5M
        rating.onChange (fun (v: RatingOnChangeEventData<int>) -> printfn "value %A" (v.value, v.event, v.``type``))
        rating.iconFilled (bundleIcon.circleFilled)
        rating.iconOutline (bundleIcon.circleRegular)
        rating.size.large
        rating.max 7
        rating.color.marigold
    ]

let ratingDisplayTest =
    Fui.ratingDisplay [
        ratingDisplay.compact true
        ratingDisplay.value 4.3
        ratingDisplay.max 10
        ratingDisplay.icon (bundleIcon.vehicleTruckBagFilled)
        ratingDisplay.color.marigold
        ratingDisplay.size.extraLarge
    ]
```