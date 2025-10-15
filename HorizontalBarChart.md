
<img width="691" height="207" alt="image" src="https://github.com/user-attachments/assets/cb3938ba-a49d-4e82-9ef2-853daa70d769" />

```fsharp
let horizontalBarChartData = [
    [
        chartProp.chartTitle "one"
        chartProp.chartData [
            [
                chartDataPoint.legend "One.One"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 1543
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color1))
            ]
            [
                chartDataPoint.legend "One.Two"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 1000
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color2))
            ]
            [
                chartDataPoint.legend "One.Three"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 547
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color3))
            ]
        ]
    ]
    [
        chartProp.chartTitle "two"
        chartProp.chartData [
            [
                chartDataPoint.legend "Two.One"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 987
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color4))
            ]
            [
                chartDataPoint.legend "Two.Two"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 1987
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color5))
            ]
        ]
    ]
    [
        chartProp.chartTitle "three"
        chartProp.chartData [
            [
                chartDataPoint.legend "Three.One"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 872
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color6))
            ]
            [
                chartDataPoint.legend "Three.Two"
                chartDataPoint.horizontalBarChartdata [
                    horizontalDataPoint.x 128
                ]
                chartDataPoint.color (Fui.getColorFromToken(Fui.dataVizPalette.color7))
            ]
        ]
    ]
]

Fui.horizontalBarChart [
    horizontalBarChart.data horizontalBarChartData
    horizontalBarChart.chartDataMode.default'
    horizontalBarChart.className "hbcstacked"
    horizontalBarChart.variant.partToWhole
]
```