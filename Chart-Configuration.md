Customizing the charts and related information is possible through the use of simple configuration files. Each page (Public Safety, Customer Service, etc.) had its own file which control how the charts on that page will be displayed. These files are written in [YAML](http://en.wikipedia.org/wiki/YAML) and use a simple structure for each chart.

### Chart Group Configuration Fields
There are several fields that control the grouping of charts, which data to use for each chart, how each chart is drawn, and the qualitative information surrounding it. 
- **group-title**: Title for this group of charts
- **group-description**: Plain text description for this group of charts
- **charts**: subsection for each chart in this group

### Chart Configuration Fields
The order chart configurations appear in this file is the order they will appear on the page. For each chart in the group there are fields which control which data to use and how it appears:
- **title**: Title for this chart. Shown above the chart.
- **summary**: A more descriptive title of the chart. Shown above the chart.
- **description**: Description of this chart. Shown below the chart.
- **note**: Any notes to help describe the data or chart. Shown below the chart in smaller font.
- **size**: The width of the chart on the page. There are four options: 'full','twothirds','half', and 'third'.
- **datasource**: Should match the Chart column from the [data file](The-Data-File)
- **targetBenchmark**: A numerical or decimal value that determines where a line is drawn to show a benchmark relative to the axis. The number or decimal must be with the range of the axis (e.g if the axis is 220 to 570, value below 220 or above 570 are invalid). 
- **targetLabel**: This is a label that is placed above the line drawn for reference.
- **targetSeries**: This is the series that it should be drawn against.  It will default to the first series if nothing is chosen.  If you have set your label to a decimal percentage and the series you have chosen is not of percentage, you will not see the line.
- **series-grouping**: Whether to group multiple Metrics in the chart. Options are: 'true', 'false'
- **series1-metric**: Whether to the Volume or Result column from the [data file](The-Data-File). Options are: 'Volume' and 'Result'.
- **series1-type**: What type of chart to draw. Options are: column, line, spline, area.
- **series1-format**: The format of the data in this series. Options are: number, percentage.
- **series1-label**: This will display in the chart as the label on the Y axis.
- **series1-min**: A numerical value either a number or decimal percentage that represents the minimum of the series. All charts are snapped to a grid for alignment between both parallel y axis.  Minimums can be set to gridlines on either of the y axis shown.  If your minimum isn't working and you have two series, then try adding a maximum to whichever series you haven't. Keep min values as close to the numerical values of the yaxis you are targeting in order for them to work. If min and max values are left blank the chart will add appropriate thresholds.
- **series1-max**: A numerical value either a number or decimal percentage that represents the maximum of the series. All charts are snapped to a grid for alignment between both parallel y axis.  Maximums can be set to gridlines on either of the y axis shown.  If your maximum isn't working and you have two series, then try adding a minimum to whichever series you haven't. Keep max values as close to the numerical values of the yaxis you are targeting in order for them to work. If min and max values are left blank the chart will add appropriate thresholds.
- **series1-useCsvMetricForXaxisLabel**: This is a boolean value of either "true" or "false" without the quotes.  If it is true, then the chart will not only display the metric from the csv on hover, it will also use that for the legend.  If it is false or blank, it will default to the original intended use.
- **series2-metric** (optional): Same as series1-metric, but for the second series.
- **series2-type** (optional): Same as series1-type, but for the second series.
- **series2-format** (optional): The format of the data in this series. Options are: number, percentage.
- **series2-label** (optional): Same as series1-label, but for the second series.
- **series2-min**: A numerical value either a number or decimal percentage that represents the minimum of the series. All charts are snapped to a grid for alignment between both parallel y axis.  Minimums can be set to gridlines on either of the y axis shown.  If your minimum isn't working and you have two series, then try adding a maximum to whichever series you haven't. Keep min values as close to the numerical values of the yaxis you are targeting in order for them to work. If min and max values are left blank the chart will add appropriate thresholds.
- **series2-max**: A numerical value either a number or decimal percentage that represents the maximum of the series. All charts are snapped to a grid for alignment between both parallel y axis.  Maximums can be set to gridlines on either of the y axis shown.  If your maximum isn't working and you have two series, then try adding a minimum to whichever series you haven't. Keep max values as close to the numerical values of the yaxis you are targeting in order for them to work. If min and max values are left blank the chart will add appropriate thresholds.
- **series2-useCsvMetricForXaxisLabel**: This is a boolean value of either "true" or "false" without the quotes.  If it is true, then the chart will not only display the metric from the csv on hover, it will also use that for the legend.  If it is false or blank, it will default to the original intended use.

### Sample Empty Configuration File
```
- group-title:
  group-description:
  charts:
    - title:
      summary:
      description:
      note:
      datasource:
      size:
      targetBenchmark:
      targetLabel:
      targetSeries:
      series-grouping:
      series1-metric:
      series1-type:
      series1-label:
      series1-min:
      series1-max:
      series1-useCsvMetricForXaxisLabel:
      series2-metric:
      series2-type:
      series2-label:
      series2-min:
      series2-max:
      series2-useCsvMetricForXaxisLabel:

    - title:
      description:
      note:
      datasource:
      size:
      targetBenchmark:
      targetLabel:
      targetSeries:
      series-grouping:
      series1-metric:
      series1-type:
      series1-label:
      series1-min:
      series1-max:
      series1-useCsvMetricForXaxisLabel:

```
#### Important Notes:
- Each _group_ section and _chart_ section should begin with a hyphen `-`. 
- Chart configuration fields should be indented one tab stop from the `charts` field.