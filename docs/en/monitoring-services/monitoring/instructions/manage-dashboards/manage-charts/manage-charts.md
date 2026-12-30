# Managing charts {params[number=1;position=prefix;anchor=monitoring-work-with-charts]}

When working with charts, you can:

- [Create a chart](#monitoring-create-custom-chart) using the parameter constructor or a PromQL query.
- [View, edit, or delete a chart](#monitoring-manage-charts).
- [Change the position and size of charts](#monitoring-edit-dashboard-layout) in a section.
- [Manage chart visibility](#monitoring-manage-visible) in the section preview.

## Creating a chart {params[number=1.1;position=prefix;anchor=monitoring-create-custom-chart]}

You can visualize resource metrics by creating a chart using the parameter constructor or direct queries in PromQL.

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring** → **Dashboards** section.
1. Go to the **My charts** tab.
1. Click the **Create chart** button.
1. Select one of the modes:

    <tabs>
    <tablist>
    <tab>By parameters</tab>
    <tab>By query</tab>
    </tablist>
    <tabpanel>
    
    

    Use this mode to quickly customize the visualization without knowing the query syntax.

    1. Select the `By parameters` option and click **Next**.
    1. In the **Configuration** block, specify the parameters:

        - **Name**: chart name.
        - **Section**: select an existing dashboard section or create a new one. You need sections for grouping charts on the dashboard.
        - **Resource type**: specify the resource to build the chart for.
        - **Chart type**: select the visualization type.

            - **Linear** — a chart for changes in metrics over time. This type is useful for tracking CPU, memory, and traffic.
            - **Bar chart** — the distribution of metric values over intervals.
            - **Pie chart** — the share of each value in the total amount.
            - **Digital** — the current aggregated metric value (number).
            - **Bar** — vertical or horizontal columns. This type is convenient for comparing values among resources.
            - **Binary** — one of the two states (true or false) based on the query result.

    1. In the **Parameters** block, click **Configure**.
    1. Configure the metric to display:

        - Select the **Metric category**, **Metric name**, and **Unit**.
        - Click **Add label** to configure data filtering.
        - Select an **Aggregation function**.
        - If necessary, select a value in the **Grouping** list.

    1. (Optional) To display several metrics on the chart, click **Add metric** and configure its parameters.
    1. Click **Create**.

    
    
    </tabpanel>
    <tabpanel>
    
    

    Use this mode to flexibly configure complex selections using PromQL.

    1. Select the `By query` option and click **Next**.
    1. Specify the parameters:

        - **Name**: chart name.
        - **Section**: select an existing dashboard section or create a new one. You need sections for grouping charts on the dashboard.
        - **Resource type**: specify the resource to build the chart for.
        - **Chart type**: select the visualization type.

            - **Linear** — a chart for changes in metrics over time. This type is useful for tracking CPU, memory, and traffic.
            - **Bar chart** — the distribution of metric values over intervals.
            - **Pie chart** — the share of each value in the total amount.
            - **Digital** — the current aggregated metric value (number).
            - **Bar** — vertical or horizontal columns. This type is convenient for comparing values among resources.
            - **Binary** — one of the two states (true or false) based on the query result.

    1. In the **Query body** field, enter the query for metrics. Use the [PromQL syntax](../../../concepts/architecture#monitoring-mon-read-metrics).
    1. Click **Create**.

    
    
    </tabpanel>
    </tabs>

## Viewing, editing, and deleting charts {params[number=1.2;position=prefix;anchor=monitoring-manage-charts]}

You can change the chart settings, view charts in the detailed mode, or delete them.

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring** → **Dashboards** section.
1. Go to the **My charts** tab.
1. Open the section with the required chart using one of the methods:

    - Click the section name.
    - Click **Go to section**.

1. Hover over the chart and click the ![ ](/en/assets/more-icon.svg "inline") icon in its upper corner.
1. Select the required action:

    - **Details**: open the expanded chart view for detailed analysis.
    - **Edit chart**: change the metrics, visualization type, or the chart name.
    - **Delete chart**: delete the chart.

## Changing chart position and size {params[number=1.3;position=prefix;anchor=monitoring-edit-dashboard-layout]}

You can move charts in a section and change their size.

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring** → **Dashboards** section.
1. Go to the **My charts** tab.
1. Open the section with the required charts.
1. Change the chart position or size:

    - To move a chart, drag it to the required place in the section.
    - To resize a chart, drag the icon in its lower right corner.

## Managing chart visibility on the dashboard {params[number=1.4;position=prefix;anchor=monitoring-manage-visible]}

You can hide a chart from the section preview on the **My charts** tab. A hidden chart is not displayed in the general list, but remains available inside its section.

To hide a chart:

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring** → **Dashboards** section.
1. Go to the **My charts** tab.
1. Open the section with the required chart using one of the methods:

    - Click the section name.
    - Click **Go to section**.

1. Hover over the chart and click the ![ ](/en/assets/more-icon.svg "inline") icon in its upper corner.
1. Select the **Hide from preview** option.

To show a chart in the preview:

1. [Go to](https://msk.cloud.vk.com/app/en) your VK Cloud management console.
1. Go to the **Monitoring** → **Dashboards** section.
1. Go to the **My charts** tab.
1. Open the section with the required chart by clicking **Go to section**.
1. Hover over the chart and click the ![ ](/en/assets/more-icon.svg "inline") icon in its upper corner.
1. Select the **Show in preview** option.
