
<img width="161" height="37" alt="image" src="https://github.com/user-attachments/assets/d9e45771-f21c-4f1e-8e20-ecefda3be2ec" />

```fsharp 
let sparklineData = [
    chart.chartTitle "10.21"
    chart.lineChartData [
        [
            lineChartPoints.legend "19.64"
            lineChartPoints.color (Fui.getColorFromToken Fui.dataVizPalette.color1)
            lineChartPoints.data [
                [ lineChartDataPoint.x 1; lineChartDataPoint.y 58.13 ]
                [ lineChartDataPoint.x 2; lineChartDataPoint.y 140.98 ]
                [ lineChartDataPoint.x 3; lineChartDataPoint.y 20 ]
                [ lineChartDataPoint.x 4; lineChartDataPoint.y 89.7 ]
                [ lineChartDataPoint.x 5; lineChartDataPoint.y 99 ]
                [ lineChartDataPoint.x 6; lineChartDataPoint.y 13.28 ]
                [ lineChartDataPoint.x 7; lineChartDataPoint.y 31.32 ]
                [ lineChartDataPoint.x 8; lineChartDataPoint.y 10.21 ]
            ]
        ]
    ]
]

Fui.sparkline [
    sparkline.data sparklineData
    sparkline.showLegend true
]
```