
![2024-06-0711-13-05-ezgif com-video-to-gif-converter](https://github.com/sydsutton/FS.FluentUI/assets/83406605/f939ccbc-88b2-45f3-923b-d1b49ef9ecdb)

```fsharp
type MotionStyles = {
    container: string
    card: string
    item: string
    description: string
    controls: string
}

let useMotionStyles = Fui.makeStyles<MotionStyles> [
    "container", [
        style.display.grid
        style.gridTemplateColumns [(length.fr 1)]
        style.gap (length.px 10)
    ]
    "card", [
        style.display.flex
        style.flexDirection.column
        style.border (tokens.strokeWidthThicker, borderStyle.solid, tokens.colorNeutralForeground3)
        style.borderRadius (length.px 5)
        style.padding (length.px 10)
        style.alignItems.center
    ]
    "item", [
        style.backgroundColor tokens.colorBrandBackground
        style.border (tokens.strokeWidthThicker, borderStyle.solid, tokens.colorTransparentStroke)
        style.borderRadius (length.percent 50)
        style.width (length.px 100)
        style.height (length.px 100)
    ]
    "description", [
        style.margin (length.px 5)
    ]
    "controls", [
        style.display.flex
        style.flexDirection.column
        style.marginTop (length.px 20)
        style.border (tokens.strokeWidthThicker, borderStyle.solid, tokens.colorNeutralForeground3)
        style.borderRadius (length.px 5)
        style.padding (length.px 10)
    ]
]

[<ReactComponent>]
let PresenceComponentTest () =
    let styles = useMotionStyles ()
    let motionRef: IRefValue<MotionImperativeRef option> = React.useRef (None)
    let visible, setVisible = React.useState false

    let DropIn = Fui.createPresenceComponent {
        enter = [
                atomMotion.keyframes [
                    [ style.transform [ transform.rotate -30; transform.translateY (length.percent -100) ]; style.opacity 0.0 ]
                    [ style.transform [ transform.rotate -90; transform.translateX (length.percent -50) ]; style.opacity 0.5 ]
                    [ style.transform [ transform.rotate 0; transform.translateY (length.percent 0) ]; style.opacity 1.0 ]
                ]
                atomMotion.duration 2000
            ]
        exit = [
            atomMotion.keyframes [
                [ style.opacity 1.0; style.opacity 0.0 ]
            ]
            atomMotion.duration 1000
        ]
    }

    Html.div [
        Html.div [
            prop.className styles.container
            prop.children [
                Html.div [
                    prop.className styles.card
                    prop.children [
                        DropIn [
                            presenceComponent.imperativeRef motionRef
                            presenceComponent.visible visible
                            presenceComponent.children [
                                Html.div [ prop.className styles.item ]
                            ]
                        ]
                        Html.code [
                            prop.className styles.description
                            prop.text "Drop in"
                        ]
                    ]
                ]
            ]
        ]

        Html.div [
            prop.className styles.controls
            prop.children [
                Html.div [
                    Fui.checkbox [
                        checkbox.label (Html.code "visible")
                        checkbox.checked' visible
                        checkbox.onChange (fun (_: bool) -> setVisible (visible |> not))
                    ]
                ]
            ]
        ]
    ]

```