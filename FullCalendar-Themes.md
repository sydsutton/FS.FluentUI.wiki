## You can choose between a default theme that doesn't require any plugins: 

```fsharp
calendar.themeSystem.standard
```

## You can choose a Bootstrap theme that require plugins and html links: 

(In index.html's head)
#### For Bootstrap5: 
```html
<link href='https://cdn.jsdelivr.net/npm/bootstrap@5.1.3/dist/css/bootstrap.min.css' rel='stylesheet'>
<link href='https://cdn.jsdelivr.net/npm/bootstrap-icons@1.8.1/font/bootstrap-icons.css' rel='stylesheet'>
```
, then: 
```fsharp
calendar.plugins [ Plugin.bootstrap5Plugin ]
calendar.themeSystem.bootstrap5
```
#### For Bootstrap4: 
```html
<link href='https://cdn.jsdelivr.net/npm/bootstrap@4.5.0/dist/css/bootstrap.css' rel='stylesheet'>
<link href='https://cdn.jsdelivr.net/npm/@fortawesome/fontawesome-free@5.13.1/css/all.css' rel='stylesheet'>
```
, then: 
```fsharp
calendar.plugins [ Plugin.bootstrapPlugin ]
calendar.themeSystem.bootstrap
```

## OR you can choose between various [Bootswatch](https://bootswatch.com/) themes (see full list of themes [here](https://fullcalendar.io/demos)): 

run `npm install bootswatch`

```fsharp 
calendar.themeSystem.sketchy
```

### NOTE: If using FS.FullCalendar in conjunction with FS.FluentUI, you must place the `calendar` outside of the root `Fui.fluentProvider` if you want to use one of the bootswatch themes. If you don't do this, the coloring will still change, but bootswatch won't be able to override styles such as fontFamily.