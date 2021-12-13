# Structure
## Layout

### Features
#### mainnet/testnet

#### compare dropdown

#### dark mode

## Graphcard

  
# Visualization Components
## Brush Area Chart
 Used for the following charts: 
* Total NEAR Accounts

### Props

### Data

### Graph

### Features

## Barchart
Used for the following charts: 
* Top NEAR Apps

### Props
* ```data``` - dataset for graph
* ```app_data``` - dataset for logos and app names
* ```x``` - name of x-axis variable
* ```y``` - name of x-axis variable
* ```compare``` - value of compare time period (30, 60, 90)
* ```label_type``` - variable controlling whether each bar is labeled with a number or percent (takes either "Number" of "Percent")
* ```goals``` - array taking values to set milestone markers on graph
* ```setTooltip``` - react hook used to set the tooltips when hovering on each bar
* ```dark``` - boolean toggling Dark Mode

### Data
* ```data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountssummary)
* ```app_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#apps-1)

The data processing for this graph involves sorting and filtering the data to show only the top 10 apps (based on number of accounts). The data is also adjusted to reflect the correct comparison time period based on the ```compare``` prop.

### Graph
The graph is built using d3 and leverages `rect` elements to create a stacked bar chart. Each stack consists of two elements - the `.pre-growth-bar`, which is all accounts created outside the comparison period, and the `.growth-bar`, which is all accounts created during the comparison period (in the last _XX_ number of days).

### Features
* **Tooltip** - The tooltip is implemented using the `setTooltip` prop, which is a react hook defined in _index.js_. On hover, the hook is passed an object which sets the content, location, and visibility of the tooltip. This then is passed to the `Tooltip` component in _index.js_ and sets the tooltip accordingly. The `Tooltip` element itself is defined in its own _tooltip.js_ component file.

* **Label Switch** -  The label switch is defined in _Graphcard.js_ and is a customized version of [react-switch](https://yarnpkg.com/package/react-switch). On change, it utilizes the `handleLabel` function, which in turn uses the `setChecked` and `setLabel` react hooks. The `setLabel` hook controls the `label` variable, which is passed into the `Barchart` element via the `label_type` prop. As noted in the props section, this prop takes in either "Number" or "Percent", which controls with the growth label on the barchart displays as _+XX%_ or _+X,XXX_.

## Area Chart
Used for the following charts: 
* Total NEAR Accounts by App
* NEAR Account Growth By App

### Props
* ```account_data``` - dataset for Overview
* ```app_data``` - dataset for Top 10 view
* ```x``` - name of x-axis variable
* ```y``` - name of x-axis variable
* ```compare``` - value of compare time period (30, 60, 90)
* ```growth``` - boolean controlling whether the graph starts from 0
* ```detail``` - boolean toggling Overview and Top 10
* ```dark``` - boolean toggling Dark Mode

### Data
* ```account_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#accountstotal)
* ```app_data``` - [Source](https://github.com/datacult/near-stats/wiki/API#appsaccountstotal)

_Need to add in info about the data cleaning/processing_

### Graph
The graph is built using d3 and leverages the `.line()` and `.area()` functions. It consists of two views: the overview area chart and the top 10 line chart. The Overview chart uses both `.line()` and `.area()`, with the `.area()` function drawing the stacked area chart and the `.line()` function drawing the highlighted lines at the top of each sub-area. The Top 10 view uses just the `.line()` function to draw the individual lines for each of the Top 10 apps. The `detail` prop controls which view is showing by adjusting the opacity of the respective elements. The `growth` prop adjusts whether the data is manipulated to start at 0 to emphasize the account growth across the apps (this method is used for _NEAR Account Growth By App_).

### Features
* **Tooltip** - The tooltip is implemented using the technique showcased on this [blocks example](https://bl.ocks.org/fabiomainardi/3976176cb36e718a608f). It uses an overlay rectangle to collect the hover value on the x-axis and then calculate the relevant position of the tooltip element (a combination of the `circle`, `rect`, and `text` elements) as well as the appropriate y-value to display. Each line has its own separate tooltip element. In this case, the elements both have the class ```.area-tooltip``` and then are referred to using the variable names ```other_app_tooltip``` and ```top_app_tooltip```.

* **MoveToFront** - The MoveToFront function:


       d3.selection.prototype.moveToFront = function() {
                return this.each(function(){
                  this.parentNode.appendChild(this);
                });
              };

    This function is used to combat the overlap in the Top 10 view. In order to prevent any of the top 10 apps from being hidden, the move to front function controls the group of elements pertaining to each app (this group has the `path`, `rect`, and `text` elements that make up the line and label). When the mouse hovers on any part of the group, the entire group is brought to the front of the svg, rendering it visible to the user and allowing them to view each one uninhibited. 

## Data Table
Used for the following charts: 
* Near App Momentum

### Props

### Data

### Table

### Features
