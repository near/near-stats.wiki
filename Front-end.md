## Layout

_Need context here about the flexbox wrapping/mobile view_

### Header
#### mainnet/testnet dropdown

#### Compare dropdown
The compare dropdown allows the user to select between three periods of time (30, 60 or 90 days) that will affect each graph or table inside the graphcards.

#### Dark mode switch
The dark mode switch is a customized version of [react-switch](https://yarnpkg.com/package/react-switch) and allows the user to change the UI of the page into dark mode or light mode. It uses _theme.js_ to change the active scss theme in __colors.scss_, which then adjusts the styling across all the scss files.

### Graphcard
#### Props
* ```icon``` - path to png file for the title icon
* ```title``` - title string
* ```children``` - prop reference child content of the graphcard
* ```size``` - "full" or "half", determines how much space a card occupies on a traditional computer screen
* ```setGoals``` - react hook for goals dropdown on brushed area chart
* ```setMilestones``` - react hook for milestones dropdown on barchart
* ```setDetail``` - react hook for Overview/Top 10 dropdown on _Total NEAR Accounts by App_
* ```setDetail1``` - react hook for Overview/Top 10 dropdown on _NEAR Account Growth By App_
* ```label_type``` - variable controlling label switch on barchart
* ```setLabel``` - react hook for label switch on barchart
* ```dateCompare``` -  variable controlling compare period displayed with title

#### Details
The graphcard is an element set up to read in the title, icon, and appropriate features for each visualization. The title is fed through multiple if statements to conditionally render the select and switch elements, as needed. Finally each visualization is passed in and placed where the `children` prop is set inside the graphcard element.

#### Features
* **Share Button**
The share button allows the user to download a screenshot of the selected visualization to their downloads folder and copy it to their clipboard. The user needs to click on the `Share Button` for the download to begin. It uses a third party plug in called ´html2canvas´. For more information about it please reference the [html2canvas documentation](https://html2canvas.hertzen.com/)

### Footer

#### Report a Bug
The report a bug button redirects the user to the [issues portal](https://github.com/datacult/near-stats/issues) on github. The user can submit any bugs issues or track features.
  
## Visualization Components
### Brushed Area Chart
 Used for the following charts: 
* Total NEAR Accounts

_Note:_ This chart is made up of two components - _brushedAreaChart.js_ and _brushChart.js_. The _brushedAreaChart.js_ component controls the upper graph that zooms in and all of it's corresponding elements, while _brushChart.js_ controls the lower graph which manages the brush zoom feature. The code leverages the techniques laid out in this [brushChartChild](https://github.com/muratkemaldar/using-react-hooks-with-d3/blob/14-brush-2/src/BrushChartChild.js) and [brushChart](https://github.com/muratkemaldar/using-react-hooks-with-d3/blob/14-brush-2/src/BrushChart.js) example.

#### Props
_brushedAreaChart.js_
* ```data``` - dataset for actual values (passed through the children prop of _brushChart.js_)
* ```prediction_data``` - dataset for predicted values (passed through the children prop of _brushChart.js_)
* ```x``` - name of x-axis variable
* ```y``` - name of y-axis variable
* ```compare``` - value of compare time period in days (30, 60, 90)
* ```goals``` - array taking values to set goals on graph
* ```selection``` - array with two elements: the start date of the brush zoom period, and the end date of the brush zoom period (passed through the children prop of _brushChart.js_)

_brushChart.js_
* ```data``` - dataset for actual values
* ```x``` - name of x-axis variable
* ```y``` - name of y-axis variable
* ```children``` - prop to reference child chart component (in this case `brushedAreaChart`)

#### Data
_Both components are passed the same data_
* ```data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountstotal)
* ```prediction_data``` - The prediction data is calculated in _brushChart.js_ by using a polynomial regression to predict the values 90 days past the latest data point. It maintains the same data structure as the original dataset.


#### Graph
Both pieces of the graph are built using d3 and leverage the `.line()` and `.area()` functions. The charts use both `.line()` and `.area()`, with the `.area()` function drawing the area chart and the `.line()` function drawing the highlighted line at the top of the area. The charts use almost identical elements, with the exception being that the y-axis is scaled differently to fit `brushedAreaChart` in a taller space and the x-axis is scaled differently for `brushedAreaChart` based on the selection that is passed through `brushChart`.

#### Features
* **Tooltip** - The tooltip is implemented using the technique showcased on this [blocks example](https://bl.ocks.org/fabiomainardi/3976176cb36e718a608f). It uses an overlay rectangle to collect the hover value on the x-axis and then calculate the relevant position of the tooltip element (a combination of the `circle`, `rect`, and `text` elements) as well as the appropriate y-value to display. The tooltip is only relevant to the `current-data-line` as the prediction line is not meant to provide an exact value.

* **Goals** - The goals dropdown allows the user to add in goal lines to the graph. The user selects the value they want to set as the goal from the pre-determined list of values and the corresponding line will be added to the graph. The dropdown is set to allow multiple goals to be added to the chart


### Barchart
Used for the following charts: 
* Top NEAR Apps

#### Props
* ```data``` - dataset for graph
* ```app_data``` - dataset for logos and app names
* ```x``` - name of x-axis variable
* ```y``` - name of y-axis variable
* ```compare``` - value of compare time period (30, 60, 90)
* ```label_type``` - variable controlling whether each bar is labeled with a number or percent (takes either "Number" of "Percent")
* ```goals``` - array taking values to set milestone markers on graph
* ```setTooltip``` - react hook used to set the tooltips when hovering on each bar

#### Data
* ```data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountssummary)
* ```app_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#apps-1)

The data processing for this graph involves sorting and filtering the data to show only the top 10 apps (based on number of accounts). The data is also adjusted to reflect the correct comparison time period based on the ```compare``` prop.

#### Graph
The graph is built using d3 and leverages `rect` elements to create a stacked bar chart. Each stack consists of two elements - the `.pre-growth-bar`, which is all accounts created outside the comparison period, and the `.growth-bar`, which is all accounts created during the comparison period (in the last _XX_ number of days).

#### Features
* **Tooltip** - The tooltip is implemented using the `setTooltip` prop, which is a react hook defined in _index.js_. On hover, the hook is passed an object which sets the content, location, and visibility of the tooltip. This then is passed to the `Tooltip` component in _index.js_ and sets the tooltip accordingly. The `Tooltip` element itself is defined in its own _tooltip.js_ component file.

* **Label Switch** -  The label switch is defined in _Graphcard.js_ and is a customized version of [react-switch](https://yarnpkg.com/package/react-switch). On change, it utilizes the `handleLabel` function, which in turn uses the `setChecked` and `setLabel` react hooks. The `setLabel` hook controls the `label` variable, which is passed into the `Barchart` element via the `label_type` prop. As noted in the props section, this prop takes in either "Number" or "Percent", which controls with the growth label on the barchart displays as _+XX%_ or _+X,XXX_.

* **Milestones** - The milestones dropdown allows the user to add in milestone markers to the graph. The user selects the value they want to set as the milestone from the pre-determined list of values and the corresponding line will be added to the graph. The dropdown is set to allow multiple milestones to be added to the chart

* **Link to Apps** - The app icons are linked to the app's corresponding website. The user needs to click on the app icon next to the name of it to deploy the website in a new tab.

### Area Chart
Used for the following charts: 
* Total NEAR Accounts by App
* NEAR Account Growth By App

#### Props
* ```account_data``` - dataset for Overview
* ```app_data``` - dataset for Top 10 view
* ```x``` - name of x-axis variable
* ```y``` - name of y-axis variable
* ```compare``` - value of compare time period (30, 60, 90)
* ```growth``` - boolean controlling whether the graph starts from 0
* ```detail``` - boolean toggling Overview and Top 10

#### Data
* ```account_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#accountstotal)
* ```app_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountstotal)

_Need to add in info about the data cleaning/processing_

#### Graph
The graph is built using d3 and leverages the `.line()` and `.area()` functions. It consists of two views: the overview area chart and the top 10 line chart. The Overview chart uses both `.line()` and `.area()`, with the `.area()` function drawing the stacked area chart and the `.line()` function drawing the highlighted lines at the top of each sub-area. The Top 10 view uses just the `.line()` function to draw the individual lines for each of the Top 10 apps. The `detail` prop controls which view is showing by adjusting the opacity of the respective elements. The `growth` prop adjusts whether the data is manipulated to start at 0 to emphasize the account growth across the apps (this method is used for _NEAR Account Growth By App_).

#### Features
* **Tooltip** - The tooltip is implemented using the technique showcased on this [blocks example](https://bl.ocks.org/fabiomainardi/3976176cb36e718a608f). It uses an overlay rectangle to collect the hover value on the x-axis and then calculate the relevant position of the tooltip element (a combination of the `circle`, `rect`, and `text` elements) as well as the appropriate y-value to display. Each line has its own separate tooltip element. In this case, the elements both have the class ```.area-tooltip``` and then are referred to using the variable names ```other_app_tooltip``` and ```top_app_tooltip```.

* **MoveToFront** - The MoveToFront function:


       d3.selection.prototype.moveToFront = function() {
                return this.each(function(){
                  this.parentNode.appendChild(this);
                });
              };

    This function is used to combat the overlap in the Top 10 view. In order to prevent any of the top 10 apps from being hidden, the move to front function controls the group of elements pertaining to each app (this group has the `path`, `rect`, and `text` elements that make up the line and label). When the mouse hovers on any part of the group, the entire group is brought to the front of the svg, rendering it visible to the user and allowing them to view each one uninhibited. 

### Data Table
Used for the following charts: 
* Near App Momentum

#### Props
* ```account_data``` - dataset for datatable
* ```app_data``` - dataset for logos and app names
* ```name``` - header title for App column
* ```accounts``` - header title for Total Accounts column
* ```thirty``` - header title for last 30 days column
* ```ninety``` - header title for last 90 days column

#### Data
* ```data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountssummary)
* ```app_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#apps-1)

#### Table
The table is built using [Material-UI v.5.2.4](https://mui.com/)  `Table` component using this [documentation](https://mui.com/components/tables/#main-content). The component is created using a sortable header that is inserted into the base table in place of the original header row (based on the [Material-UI sort example](https://mui.com/components/tables/#sorting-amp-selecting). The component then leverages the `map()` function to insert rows for each app in the api.

#### Features
* **Sorting** - Sorting allows the user to order the table based on any of the columns. To sort by a specific column, the user clicks on the column name and then can click again to switch from ascending to descending order.
* **Link to Apps** - The app icons are linked to the app's corresponding website. The user needs to click on the app icon next to the name of it to deploy the website in a new tab.


