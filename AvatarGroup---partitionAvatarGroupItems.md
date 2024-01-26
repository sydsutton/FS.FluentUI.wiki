![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/8734ec00-d8c0-418b-a423-878faff5fbec)

```fsharp
let avatarGroup =
    let names = [
        "Johnie McConnell"
        "Allan Munger"
        "Erik Nason"
        "Kristin Patterson"
        "Daisy Phillips"
        "Carole Poland"
        "Carlos Slattery"
        "Robert Tolbert"
        "Kevin Sturgis"
        "Charlotte Waltson"
        "Elliot Woodward"
    ]

    let spreadPartition = Fui.partitionAvatarGroupItems [
        partitionAvatarGroupItemsOptions.items names
        partitionAvatarGroupItemsOptions.layout.spread
    ]

    let piePartition = Fui.partitionAvatarGroupItems [
        partitionAvatarGroupItemsOptions.items names
        partitionAvatarGroupItemsOptions.layout.pie
        partitionAvatarGroupItemsOptions.maxInlineItems 10
    ]

    Fui.stack [
        stack.horizontal false
        stack.children [
            Fui.avatarGroup [
                avatarGroup.layout.spread
                avatarGroup.size.``56``
                avatarGroup.children [
                    yield! spreadPartition.inlineItems |> Array.map (fun n ->
                        Fui.avatarGroupItem [
                            avatarGroupItem.name n
                            avatarGroupItem.key n
                        ]
                    )
                    Fui.avatarGroupPopover [
                        yield! spreadPartition.overflowItems |> Array.map (fun n ->
                            Fui.avatarGroupItem [
                                avatarGroupItem.name n
                                avatarGroupItem.key n
                            ]
                        )
                    ]
                ]
            ]
            Fui.avatarGroup [
                avatarGroup.layout.pie
                avatarGroup.size.``56``
                avatarGroup.children [
                    yield! piePartition.inlineItems |> Array.map (fun n ->
                        Fui.avatarGroupItem [
                            avatarGroupItem.name n
                            avatarGroupItem.key n
                        ]
                    )
                    Fui.avatarGroupPopover [
                        yield! piePartition.overflowItems |> Array.map (fun n ->
                            Fui.avatarGroupItem [
                                avatarGroupItem.name n
                                avatarGroupItem.key n
                            ]
                        )
                    ]
                ]
            ]
        ]
    ]
```