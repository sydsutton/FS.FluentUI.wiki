⚠️The overflow property in this example does not work as expected yet. Under construction.⚠️

```fsharp
type Styles = { breadcrumb: string }

let useStyles: unit -> Styles = Fui.makeStyles [
    "breadcrumb", [
        style.backgroundColor Theme.tokens.colorNeutralBackground2
        style.overflow.hidden
        style.padding (length.px 25)
        style.height (length.px 50)
        style.minWidth (length.px 150)
        style.zIndex 0
        style.resize.horizontal
        style.maxWidth (length.px 600)
    ]
]

[<ReactComponent>]
let BreadcrumbTest () =
    let styles = useStyles()

    let partitionBreadcrumbItems = Fui.partitionBreadcrumbItems [
        partitionBreadcrumbItemsOptions.items buttonItems
        partitionBreadcrumbItemsOptions.maxDisplayedItems 4
    ]

    let startItems, overflowItems, endItems =
        partitionBreadcrumbItems.startDisplayedItems,
        partitionBreadcrumbItems.overflowItems,
        partitionBreadcrumbItems.endDisplayedItems

    Fui.stack [
        stack.horizontal true
        stack.className styles.breadcrumb
        stack.children [
            Fui.overflow [
                overflow.children (
                    Fui.breadcrumb [
                        yield! startItems |> Array.map (fun b -> RenderButton b false) |> Array.toList
                        ControlledOverflowMenu partitionBreadcrumbItems
                        Fui.breadcrumbDivider []
                        if endItems.Length <> 0 then
                            yield!
                                endItems
                                |> Array.map (fun b ->
                                    let isLastItem = b.key = buttonItems.Length - 1
                                    RenderButton b isLastItem
                                )
                                |> Array.toList
                    ]
                )
            ]
        ]
    ]
```