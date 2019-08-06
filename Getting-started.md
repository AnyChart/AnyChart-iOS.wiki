Before creating your first iOS application with AnyChart library make sure that [Cocoapods](https://cocoapods.org/) is installed on your computer.

Create a new Xcode project.


<table>
    <tr>
        <td>
            <h3 align="center">New Xcode project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_1.png" alt="Signel View App">
        </td>
    </tr>
</table>

Choose "Single View App".
<table>
    <tr>
        <td>
            <h3 align="center">Single View App</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_2.png" alt="Signel View App">
        </td>
    </tr>
</table>

Fill product name, organization name, and organization identifier.
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_3.png" alt="Create new project">
        </td>
    </tr>
</table>

When you click Next, you'll be prompted for a location to save it. Also, you could enable "Create a Git repository".

Close all Xcode projects. Go to the project location in the terminal. Create a POD file in your project by executing the command:

```
pod init
```

Open the `Podfile` in the project folder and type in `pod 'AnyChartiOS', '~> 1.0.3'` in target section just like it is shown at the screenshot below to include the AnyChartiOS framework version 1.0.3. For using the latest version you can paste the name of the POD without specifying a certain version `pod 'AnyChartiOS'`.
<table>
    <tr>
        <td>
            <h3 align="center">Install AnyChartiOS POD</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_4.png" alt="Add framework">
        </td>
    </tr>
</table>

To install the `AnyChartiOS` POD execute the following command (the first installation may take some time):

```
pod install
```

Now open the `.xcworkspace` file from the project directory in Xcode.
<table>
    <tr>
        <td>
            <h3 align="center">Open project workspace</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_5.png" alt="Add framework">
        </td>
    </tr>
</table>

Go to the "Main.storyboard" and set "AnyChartView" in custom class for your View.
<table>
    <tr>
        <td>
            <h3 align="center">Storyboard</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_6.png" alt="Storyboard">
        </td>
    </tr>
</table>

Now click on the "Assistant editor" (two intersected circles at the top) and connect your AnyChartView to the ViewController. To do that, press and hold down the CTRL key while you drag your AnyChartView to the ViewController. Name it as "anyChartView".
<table>
    <tr>
        <td>
            <h3 align="center">Assistant editor</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_7.gif" alt="Assistant editor">
        </td>
    </tr>
</table>

Go to the ViewController and make sure you have import "AnyChartiOS" at the top of your ViewController. 
<table>
    <tr>
        <td>
            <h3 align="center">Import AnyChartiOS</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_8.png" alt="Assistant editor">
        </td>
    </tr>
</table>

Add code in the "viewDidLoad" method. For example, if you want to create a simple pie chart:
```swift
let chart = AnyChart.pie()

let data: Array<DataEntry> = [
    ValueDataEntry(x: "Apples", value: 6371664),
    ValueDataEntry(x: "Pears", value: 789622),
    ValueDataEntry(x: "Bananas", value: 7216301),
    ValueDataEntry(x: "Grapes", value: 1486621),
    ValueDataEntry(x: "Oranges", value: 1200000)
]
chart.data(data: data)

chart.title(settings: "Fruits imported in 2015 (in kg)")

anyChartView.setChart(chart: chart)
```
<table>
    <tr>
        <td>
            <h3 align="center">Pie Chart</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_9.png" alt="Pie Chart">
        </td>
    </tr>
</table>

Run your project.
<table>
    <tr>
        <td>
            <h3 align="center">Running project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_10.png" alt="Running project">
        </td>
    </tr>
</table>