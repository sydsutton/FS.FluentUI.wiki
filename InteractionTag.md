![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/a3cb7cd6-cd20-4f8e-9191-c57fef5a8b8a)
![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/2746fb5d-61c0-4744-9dd4-c3ccd5067a0f)
![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/da0e1bb7-892f-4fbc-aeb5-5d535e8bfd07)


```fsharp
[<ReactComponent>]
let InteractionTagTest() =
    let liked, setLiked = React.useState false
    
    Fui.interactionTag [
        Fui.popover [
            Fui.popoverTrigger [
                popoverTrigger.children (
                    Fui.interactionTagPrimary [
                        interactionTagPrimary.hasSecondaryAction true
                        interactionTagPrimary.id "golden-retreiver-primary"
                        interactionTagPrimary.children [
                            Fui.text "Golden Retriever"
                        ]
                    ]
                )
            ]
            Fui.popoverSurface [
                Fui.link [
                    link.href "https://en.wikipedia.org/wiki/Golden_Retriever"
                    link.text "Find out more on wiki"
                ]
                Html.ul [
                    Html.li "Size: Medium to large-sized dog breed."
                    Html.li "Coat: Luxurious double coat with a dense, water-repellent outer layer and a soft, dense undercoat."
                    Html.li "Color: Typically a luscious golden or cream color, with variations in shade."
                    Html.li "Build: Sturdy and well-proportioned body with a friendly and intelligent expression."
                ]
            ]
        ]
        Fui.tooltip [
            tooltip.content (if liked then "unlike" else "like")
            tooltip.relationship.label
            tooltip.children (
                Fui.interactionTagSecondary [
                    interactionTagSecondary.onClick (fun _ -> setLiked (liked |> not))
                    interactionTagSecondary.ariaLabelledBy "golden-retriever-primary golden-retriever-secondary"
                    interactionTagSecondary.id "golden-retriever-secondary"
                    interactionTagSecondary.children [
                        if liked then Fui.icon.heartFilled [] else Fui.icon.heartRegular []
                    ]
                ]
            )
        ]
    ]
```