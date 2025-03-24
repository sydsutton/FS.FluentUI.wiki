![image](https://github.com/user-attachments/assets/526efc3d-177f-4ad4-b96a-2b2844f294fe)

```fsharp

let DEFAULT_COLOR_HSV = { h = 109; s= 1; v= 0.9; a = 1 }

[<ReactComponent>]
let ColorPickerTest () =
    let color, setColor = React.useState DEFAULT_COLOR_HSV
    let tinyColor = Fui.tinyColor color
    let backgroundColor = tinyColor.toRgbString()
    Html.div [
        Fui.colorPicker [
            colorPicker.color color
            colorPicker.onColorChange (fun (v: ColorPickerOnChangeData) -> v.color |> setColor)
            colorPicker.children [
                Fui.colorArea [
                    colorArea.inputX [
                        prop.ariaLabel "Saturation"
                    ]
                    colorArea.inputY [
                        prop.ariaLabel "Brightness"
                    ]
                ]
                Fui.colorSlider [
                    colorSlider.ariaLabel "Hue"
                ]
                Fui.alphaSlider [
                    alphaSlider.ariaLabel "Alpha"
                ]
            ]
        ]
        Html.div [
            prop.style [
                style.backgroundColor backgroundColor
                style.width 100
                style.height 100
            ]
        ]
    ]


```