![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/8690ad2b-251d-4ad9-b457-d31e444439ae)

```fsharp
type Styles = {
    backgroundColor: string
    yellowText: string
    borderRadius: string
    redText: string
}

let useStyles: unit -> Styles = Fui.makeStyles [
    "backgroundColor", [
        style.backgroundColor "red"
    ]
    "yellowText", [ style.color "yellow" ]
    "borderRadius", [
        style.borderRadius (20, 5, 20, 5)
    ]
    "redText", [ style.color.red ]
]

[<ReactComponent>]
let MergeClassesTest isYellow =
    let styles = useStyles()

    Html.div [
        prop.className (Fui.mergeClasses (styles.backgroundColor, styles.borderRadius, (if isYellow then styles.yellowText else styles.redText), "testSize" ))
        prop.children [
            Fui.text "Merge Classes Div"
        ]
    ]
```