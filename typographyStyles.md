NOTE: When using `.fontSize`, `.fontWeight`, or `.lineHeight` with Feliz.style, use `.felizFontSize`, `.felizFontWeight`, and `.felizLineHeight` instead. These parse the stringed values into something Feliz.style can use. 

![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/5d59114f-b275-4015-809d-213e7c1e5bb6)

```fsharp

let newTokens = { Theme.tokens with colorBrandStroke1 = "#cbe82e" }
let typographyStyles = Fui.typographyStyles

Html.div [
    prop.style [ style.height 200; style.width 200; style.backgroundColor newTokens.colorBrandStroke1]
    prop.children [
        Fui.text [
            text.text "Typography Styles"
            text.style [
                style.fontSize typographyStyles.title1.felizFontSize
                style.fontFamily typographyStyles.title1.fontFamily
                style.color newTokens.colorBrandBackgroundHover
                style.lineHeight typographyStyles.title1.felizLineHeight
                style.fontWeight typographyStyles.title1.felizFontWeight
            ]
        ]
    ]
]
```