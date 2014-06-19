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
- **datasource**: Should match the Chart column from the [data file](The-Data-File)
- **size**: The width of the chart on the page. There are four options: 'full','twothirds','half', and 'third'.
- **series-grouping**: Whether to group multiple Metrics in the chart. Options are: 'true', 'false'
- **series1-metric**: Whether to the Volume or Result column from the [data file](The-Data-File). Options are: 'Volume' and 'Result'.
- **series1-type**: What type of chart to draw. Options are: column, line, spline, area.
- **series1-format**: The format of the data in this series. Options are: number, percentage.
- **series1-label**: This will display in the chart as the label on the Y axis.
- **series2-metric** (optional): Same as series1-metric, but for the second series.
- **series2-type** (optional): Same as series1-type, but for the second series.
- **series2-format** (optional): The format of the data in this series. Options are: number, percentage.
- **series2-label** (optional): Same as series1-label, but for the second series.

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
      series-grouping:
      series1-metric:
      series1-type:
      series1-label:
      series2-metric:
      series2-type:
      series2-label:

    - title:
      description:
      note:
      datasource:
      size:
      series-grouping:
      series1-metric:
      series1-type:
      series1-label:
```
#### Important Notes:
- Each _group_ section and _chart_ section should begin with a hyphen `-`. 
- Chart configuration fields should be indented one tab stop from the `charts` field.
