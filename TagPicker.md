![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/8d497929-85d3-40e0-a48a-072f6a6728c2)

```fsharp

[<ReactComponent>]
let TagPickerTest () =

    let options = [
        "John Doe"
        "Jane Doe"
        "Max Mustermann"
        "Erika Mustermann"
        "Pierre Dupont"
        "Amelie Dupont"
        "Mario Rossi"
        "Maria Rossi"
    ]

    let query, setQuery = React.useState ""
    let selectedOptions, setSelectedOptions = React.useState []

    let children = Fui.useTagPickerFilter [
        useTagPickerFilter.query query
        useTagPickerFilter.options options
        useTagPickerFilter.noOptionsElement (
            Fui.tagPickerOption [
                tagPickerOption.value "no-matches"
                tagPickerOption.children "We couldn't find any matches"
            ]
        )
        useTagPickerFilter.renderOption (fun option ->
            Fui.tagPickerOption [
                tagPickerOption.secondaryContent (Fui.text "Microsoft FTE")
                tagPickerOption.key option
                tagPickerOption.media (
                    Fui.avatar [
                        avatar.shape.square
                        avatar.ariaHidden true
                        avatar.name option
                        avatar.color.colorful
                        avatar.value option
                    ]
                )
                tagPickerOption.value option
                tagPickerOption.children option
            ]
        )
        useTagPickerFilter.filter (fun (option: string) ->
            selectedOptions |> List.contains option |> not && option.ToLower().Contains(query.ToLower())
        )
    ]

    Fui.field [
        field.label "Select Employees"
        field.style [ style.maxWidth 100 ]
        field.children [
            Fui.tagPicker [
                tagPicker.onOptionSelect (fun (data: TagPickerOnOptionSelectData<MouseEvent>) ->
                    if data.value = "no-matches" then
                        ()
                    else
                        setSelectedOptions (data.selectedOptions |> Array.toList)
                        setQuery ""
                )
                tagPicker.selectedOptions selectedOptions
                tagPicker.children [
                    Fui.tagPickerControl [
                        Fui.tagPickerGroup [
                            yield! selectedOptions |> List.map (fun option ->
                                Fui.tag [
                                    tag.key option
                                    tag.shape.rounded
                                    tag.media (
                                        Fui.avatar [
                                            avatar.ariaHidden true
                                            avatar.name option
                                            avatar.color.colorful
                                        ]
                                    )
                                    tag.value option
                                    tag.children [
                                        Fui.text option
                                    ]
                                ]
                            )
                        ]
                        Fui.tagPickerInput [
                            tagPickerInput.ariaLabel "Select Employees"
                            tagPickerInput.value query
                            tagPickerInput.onTextChange (fun s -> setQuery s)
                        ]
                    ]
                    Fui.tagPickerList children
                ]
            ]
        ]
    ]
```