```fsharp
Html.div [
    prop.style [ style.height 200; style.width 200 ]
    prop.children [
        Fui.text [
            text.text "Typography Styles"
            text.style [
                style.fontFamily Fui.typographyStyles.title2.fontFamily
                style.fontWeight Fui.typographyStyles.body1Strong.fontWeight
            ]
        ]
    ]
]
```