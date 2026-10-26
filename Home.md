## FS.FluentUI Wiki

I have done my best to keep the usage of the following components/hooks as similar to the [Microsoft documentation](https://react.fluentui.dev/?path=/docs/concepts-introduction--page) as possible. 

None of these examples will be all-encompassing, so please check the official documentation for further specifics. 

**NOTE:** Any use of `Fui.stack` in these examples is preferential and is imported from `FS.FluentUI.V8toV9`, which is a separate package. A `Stack` is a container-type component that abstracts the implementation of a flexbox in order to define the layout of its children components. A `StackItem` abstracts those properties that are or can be specifically applied on flexbox's children, like grow and shrink.

### **Styling and Theming**

***
> * [FluentProvider / BrandVariants](https://github.com/sydsutton/FS.FluentUI/wiki/FluentProvider---BrandVariants)
> * [makeStyles](https://github.com/sydsutton/FS.FluentUI/wiki/makeStyles)
> * [makeResetStyles](https://github.com/sydsutton/FS.FluentUI/wiki/makeResetStyles)
> * [bundleIcon](https://github.com/sydsutton/FS.FluentUI/wiki/bundleIcon)
> * [tokens](https://github.com/sydsutton/FS.FluentUI/wiki/tokens)
> * [typographyStyles](https://github.com/sydsutton/FS.FluentUI/wiki/typographyStyles)
> * [Themes](https://github.com/sydsutton/FS.FluentUI/wiki/Themes)
> * [mergeClasses](https://github.com/sydsutton/FS.FluentUI/wiki/mergeClasses)

### **Buttons and Form Inputs**

***
> * [Button](https://github.com/sydsutton/FS.FluentUI/wiki/Button)
> * [CompoundButton](https://github.com/sydsutton/FS.FluentUI/wiki/CompoundButton)
> * [MenuButton](https://github.com/sydsutton/FS.FluentUI/wiki/MenuButton)
> * [SplitButton](https://github.com/sydsutton/FS.FluentUI/wiki/SplitButton)
> * [ToggleButton](https://github.com/sydsutton/FS.FluentUI/wiki/ToggleButton)
> * [Checkbox](https://github.com/sydsutton/FS.FluentUI/wiki/Checkbox)
> * [Combobox / Option](https://github.com/sydsutton/FS.FluentUI/wiki/Combobox)
> * [Dropdown / OptionGroup](https://github.com/sydsutton/FS.FluentUI/wiki/Dropdown--OptionGroup)
> * [Field](https://github.com/sydsutton/FS.FluentUI/wiki/Field)
> * [Input / Label](https://github.com/sydsutton/FS.FluentUI/wiki/Input---Label)
> * [Link](https://github.com/sydsutton/FS.FluentUI/wiki/Link)
> * [Radio / RadioGroup](https://github.com/sydsutton/FS.FluentUI/wiki/Radio---RadioGroup)
> * [Select](https://github.com/sydsutton/FS.FluentUI/wiki/Select)
> * [Slider](https://github.com/sydsutton/FS.FluentUI/wiki/Slider)
> * [SpinButton](https://github.com/sydsutton/FS.FluentUI/wiki/SpinButton)
> * [TextArea](https://github.com/sydsutton/FS.FluentUI/wiki/TextArea)
> * [Switch](https://github.com/sydsutton/FS.FluentUI/wiki/Switch)
> * [Icon](https://github.com/sydsutton/FS.FluentUI/wiki/Icon)
> * [SearchBox](https://github.com/sydsutton/FS.FluentUI/wiki/SearchBox)
> * [SwatchPicker / renderSwatchPickerGrid](https://github.com/sydsutton/FS.FluentUI/wiki/SwatchPicker)
> * [TagPicker / useTagPickerFilter](https://github.com/sydsutton/FS.FluentUI/wiki/TagPicker)
> * [ColorPicker](https://github.com/sydsutton/FS.FluentUI/wiki/ColorPicker)

### Compat Components
> * [DatePicker (w/ TODO)](https://github.com/sydsutton/FS.FluentUI/wiki/DatePicker)
> * [Calendar](https://github.com/sydsutton/FS.FluentUI/wiki/Calendar)
> * [TimePicker](https://github.com/sydsutton/FS.FluentUI/wiki/TimePicker)

### **Lists, Grids, and Trees**

***
> * [DataGrid / createTableColumn](https://github.com/sydsutton/FS.FluentUI/wiki/DataGrid---createTableColumn)
> * [Virtualized DataGrid](https://github.com/sydsutton/FS.FluentUI/wiki/Virtualized-DataGrid)
> * [Table](https://github.com/sydsutton/FS.FluentUI/wiki/Table)
> * [Tree](https://github.com/sydsutton/FS.FluentUI/wiki/Tree)
> * [FlatTree / useHeadlessFlatTree_unstable](https://github.com/sydsutton/FS.FluentUI/wiki/FlatTree---useHeadlessFlatTree_unstable)
> * [List / ListItem](https://github.com/sydsutton/FS.FluentUI/wiki/List---ListItem)
> * [VirtualizedList](https://github.com/sydsutton/FS.FluentUI/wiki/VirtualizedList)

### **Menus and Navigation**

***
> * [Accordion](https://github.com/sydsutton/FS.FluentUI/wiki/Accordion)
> * [Menu](https://github.com/sydsutton/FS.FluentUI/wiki/Menu)
> * [Tab / TabList](https://github.com/sydsutton/FS.FluentUI/wiki/Tab---TabList)

### **Surfaces**

***
> * [Card](https://github.com/sydsutton/FS.FluentUI/wiki/Card)
> * [Dialog](https://github.com/sydsutton/FS.FluentUI/wiki/Dialog)
> * [Divider](https://github.com/sydsutton/FS.FluentUI/wiki/Divider)
> * [Popover / Positioning](https://github.com/sydsutton/FS.FluentUI/wiki/Popover---Positioning)
> * [Portal](https://github.com/sydsutton/FS.FluentUI/wiki/Portal)
> * [Toolbar](https://github.com/sydsutton/FS.FluentUI/wiki/Toolbar)
> * [Toast / useToastController](https://github.com/sydsutton/FS.FluentUI/wiki/Toast---useToastController)
> * [Skeleton](https://github.com/sydsutton/FS.FluentUI/wiki/Skeleton)
> * [MessageBar / MessageBarGroup](https://github.com/sydsutton/FS.FluentUI/wiki/MessageBar)
> * [Drawer](https://github.com/sydsutton/FS.FluentUI/wiki/Drawer)
> * [TeachingPopover](https://github.com/sydsutton/FS.FluentUI/wiki/TeachingPopover)
> * [Carousel](https://github.com/sydsutton/FS.FluentUI/wiki/Carousel)
> * [Nav](https://github.com/sydsutton/FS.FluentUI/wiki/Nav)

### **Display and Status**

***
> * [Avatar](https://github.com/sydsutton/FS.FluentUI/wiki/Avatar)
> * [AvatarGroup / partitionAvatarGroupItems](https://github.com/sydsutton/FS.FluentUI/wiki/AvatarGroup---partitionAvatarGroupItems)
> * [Badge](https://github.com/sydsutton/FS.FluentUI/wiki/Badge)
> * [CounterBadge](https://github.com/sydsutton/FS.FluentUI/wiki/CounterBadge)
> * [PresenceBadge](https://github.com/sydsutton/FS.FluentUI/wiki/PresenceBadge)
> * [Image](https://github.com/sydsutton/FS.FluentUI/wiki/Image)
> * [Persona](https://github.com/sydsutton/FS.FluentUI/wiki/Persona)
> * [ProgressBar](https://github.com/sydsutton/FS.FluentUI/wiki/ProgressBar)
> * [Spinner](https://github.com/sydsutton/FS.FluentUI/wiki/Spinner)
> * [Tag / TagGroup](https://github.com/sydsutton/FS.FluentUI/wiki/Tag---TagGroup)
> * [InteractionTag ](https://github.com/sydsutton/FS.FluentUI/wiki/InteractionTag)
> * [Text](https://github.com/sydsutton/FS.FluentUI/wiki/Text)
> * [Tooltip](https://github.com/sydsutton/FS.FluentUI/wiki/Tooltip)
> * [InfoLabel](https://github.com/sydsutton/FS.FluentUI/wiki/InfoLabel)
> * [InfoButton](https://github.com/sydsutton/FS.FluentUI/wiki/InfoButton)
> * [Breadcrumb / partitionBreadcrumbItems](https://github.com/sydsutton/FS.FluentUI/wiki/Breadcrumb---partitionBreadcrumbItems) 
> * [Rating / RatingDisplay](https://github.com/sydsutton/FS.FluentUI/wiki/Rating)

### **Utilities**

***
> * [Overflow / Overflow Hooks](https://github.com/sydsutton/FS.FluentUI/wiki/Overflow---Overflow-Hooks)
> * [useArrowNavigationGroup](https://github.com/sydsutton/FS.FluentUI/wiki/useArrowNavigationGroup)
> * [useFocusableGroup](https://github.com/sydsutton/FS.FluentUI/wiki/useFocusableGroup)
> * [useFocusFinders](https://github.com/sydsutton/FS.FluentUI/wiki/useFocusFinders)
> * useKeyboardNavAttribute
> * [useModalAttributes](https://github.com/sydsutton/FS.FluentUI/wiki/useModalAttributes)
> * [useId](https://github.com/sydsutton/FS.FluentUI/wiki/useId)
> * [createPresenceComponent](https://github.com/sydsutton/FS.FluentUI/wiki/createPresenceComponent)
> * [createMotionComponent](https://github.com/sydsutton/FS.FluentUI/wiki/createMotionComponent)
> * [useRestoreFocusSource / useRestoreFocusTarget](https://github.com/sydsutton/FS.FluentUI/wiki/useRestoreFocusSource---useRestoreFocusTarget)

### **Preview Components / Hooks**

***
> * [Virtualizer / useStaticVirtualizerMeasure](https://github.com/sydsutton/FS.FluentUI/wiki/Virtualizer---useStaticVirtualizerMeasure)
> * [VirtualizerScrollView](https://github.com/sydsutton/FS.FluentUI/wiki/VirtualizerScrollView)
> * VirtualizerScrollViewDynamic  

### **Deprecated**

> * [Alert](https://github.com/sydsutton/FS.FluentUI/wiki/Alert)

## FS.FullCalendar 

> * [Calendar/ Draggable](https://github.com/sydsutton/FS.FluentUI/wiki/FullCalendar-Calendar--Draggable)
> * [Theming](https://github.com/sydsutton/FS.FluentUI/wiki/FullCalendar-Themes)

## FS.FluentUI.Charts 

> * [AreaChart](https://github.com/sydsutton/FS.FluentUI/wiki/AreaChart)
> * [ChartTable](https://github.com/sydsutton/FS.FluentUI/wiki/ChartTable)
> * [DonutChart](https://github.com/sydsutton/FS.FluentUI/wiki/DonutChart)
> * [FunnelChart](https://github.com/sydsutton/FS.FluentUI/wiki/FunnelChart)
> * [GanttChart](https://github.com/sydsutton/FS.FluentUI/wiki/GanttChart)
> * [GaugeChart](https://github.com/sydsutton/FS.FluentUI/wiki/GaugeChart)
> * [GroupedVerticalBarChart](https://github.com/sydsutton/FS.FluentUI/wiki/GroupedVerticalBarChart)
> * [HeatMapChart](https://github.com/sydsutton/FS.FluentUI/wiki/HeatMapChart)
> * [HorizontalBarChart](https://github.com/sydsutton/FS.FluentUI/wiki/HorizontalBarChart)
> * [HorizontalBarChartWithAxis](https://github.com/sydsutton/FS.FluentUI/wiki/HorizontalBarChartWithAxis)
> * [Legends](https://github.com/sydsutton/FS.FluentUI/wiki/Legends)
> * [LineChart](https://github.com/sydsutton/FS.FluentUI/wiki/LineChart)
> * [PolarChart](https://github.com/sydsutton/FS.FluentUI/wiki/PolarChart)
> * [SankeyChart](https://github.com/sydsutton/FS.FluentUI/wiki/SankeyChart)
> * [ScatterChart](https://github.com/sydsutton/FS.FluentUI/wiki/ScatterChart)
> * [Sparkline](https://github.com/sydsutton/FS.FluentUI/wiki/Sparkline)
> * [VerticalBarChart](https://github.com/sydsutton/FS.FluentUI/wiki/VerticalBarChart)
> * [VerticalStackedBarChart](https://github.com/sydsutton/FS.FluentUI/wiki/VerticalStackedBarChart)
> * [PolarChart](https://github.com/sydsutton/FS.FluentUI/wiki/PolarChart)