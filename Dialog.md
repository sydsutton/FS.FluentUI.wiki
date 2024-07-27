![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/986f9172-8529-4c22-91a5-f6cd8e37de9e)
![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/2b12322f-d9af-46df-88fc-949124c639db)

```fsharp
[<ReactComponent>]
let DialogTest() =
    let isOpen, setIsOpen = React.useState false
    Fui.dialog [
        dialog.open' isOpen
        dialog.onOpenChange (fun (d: DialogOpenChangeData<MouseEvent>) -> setIsOpen d.``open``)
        dialog.surfaceMotion [
            presenceMotionSlot.onMotionStart (fun (d: OnMotionData) -> printfn "surfaceMotion start %A" d.direction)
            presenceMotionSlot.onMotionFinish (fun (d: OnMotionData) -> printfn "surfaceMotion finish %A" d.direction)
        ]
        dialog.children [
            Fui.dialogTrigger [
                dialogTrigger.disableButtonEnhancement true
                dialogTrigger.children (
                    Fui.button [
                        button.text "Open dialog"
                    ]
                )
            ]
            Fui.dialogSurface [
                dialogSurface.backdropMotion [
                    presenceMotionSlot.onMotionStart (fun (d: OnMotionData) -> printfn "backdropMotion start %A" d.direction)
                    presenceMotionSlot.onMotionFinish (fun (d: OnMotionData) -> printfn "backdropMotion finish %A" d.direction)
                ]
                dialogSurface.children [
                    Fui.dialogBody [
                        Fui.dialogTitle [
                            dialogTitle.action (
                                Fui.dialogTrigger [
                                    dialogTrigger.action.open'
                                    dialogTrigger.children (
                                        Fui.button [
                                            button.children [
                                                Fui.icon.dismissRegular []
                                            ]
                                        ]
                                    )
                                ]
                            )
                            dialogTitle.as'.h1
                            dialogTitle.text "Dialog Title"
                        ]
                        Fui.dialogContent [
                            dialogContent.text "This dialog focus on the second button instead of the first"
                        ]
                        Fui.dialogActions [
                            dialogActions.position.start
                            dialogActions.children [
                                Fui.button [
                                    button.appearance.outline
                                    button.text "Third Action"
                                ]
                            ]
                        ]
                        Fui.dialogActions [
                            dialogActions.position.end'
                            dialogActions.children [
                                Fui.dialogTrigger [
                                    dialogTrigger.disableButtonEnhancement true
                                    dialogTrigger.children (
                                        Fui.button [
                                            button.appearance.secondary
                                            button.text "Close"
                                        ]
                                    )
                                ]
                                Fui.button [
                                    button.appearance.primary
                                    button.text "Do Something"
                                ]
                            ]
                        ]
                    ]
                ]
            ]
        ]
    ]
```