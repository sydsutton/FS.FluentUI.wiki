![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/be4dbe3b-1a21-4f08-8754-a0e5ee264d86)

```fsharp
[<ReactComponent>]
let VirtualizerScrollViewTest() =
    Fui.virtualizerScrollView [
        virtualizerScrollView.numItems 1000
        virtualizerScrollView.itemSize 100
        virtualizerScrollView.axis.horizontal
        virtualizerScrollView.container [
            prop.role "list"
            prop.style [
                style.height 300
                style.width (length.percent 100)
                style.padding (10, 2)
                style.gap 10
            ]
        ]
        virtualizerScrollView.children (fun (index: float) _ ->
            Fui.button [
                button.style [
                    style.width (length.percent 100)
                    style.height (length.percent 100)
                ]
                button.text $"Node-{index}"
            ]
        )
    ]

```