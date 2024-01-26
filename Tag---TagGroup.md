![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/7e7122d9-7cd8-48cc-9eda-78d75ff70d4a)
![image](https://github.com/sydsutton/FS.FluentUI/assets/83406605/c4ae6ec2-c277-4885-b4b9-bdab4ffdf1c9)

```fsharp
[<ReactComponent>]
let TagTest () =
    let visibleTags, setVisibleTags = React.useState initialTags
    Fui.tagGroup [
        tagGroup.onDismiss (fun (v: ValueProp<string>) ->
            setVisibleTags (visibleTags |> List.filter (fun t -> t.value <> v.value))
        )
        tagGroup.ariaLabel "Dismiss example"
        tagGroup.children [
            yield! visibleTags |> List.map (fun t ->
                Fui.tag [
                    tag.dismissible true
                    tag.dismissIcon [
                        prop.ariaLabel "Remove"
                    ]
                    tag.value t.value
                    tag.key t.value
                    tag.text t.children
                ]
            )
        ]
    ]
```