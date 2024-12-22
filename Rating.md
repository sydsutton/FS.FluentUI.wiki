![image](https://github.com/user-attachments/assets/26b07c26-9058-4f69-aa81-ec0adf260fb7)

```fsharp
    Fui.rating [
        rating.step.``0.5``
        rating.defaultValue 4.5M
        rating.onChange (fun (v: RatingOnChangeEventData<int>) -> printfn "value %A" (v.value, v.event, v.``type``))
        rating.iconFilled bundleIcons.circle.Filled
        rating.iconOutline bundleIcons.circle.Regular
        rating.size.large
        rating.max 7
        rating.color.marigold
    ]
    Fui.ratingDisplay [
        ratingDisplay.compact true
        ratingDisplay.value 4.3
        ratingDisplay.max 10
        ratingDisplay.icon bundleIcons.circle.Filled
        ratingDisplay.color.marigold
        ratingDisplay.size.extraLarge
    ]
```