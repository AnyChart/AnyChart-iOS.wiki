Create a new project and choose "Single View App".
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_1.png" alt="Create new project">
        </td>
    </tr>
</table>

Fill product name, organization name, and organization indentifier.
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_2.png" alt="Create new project">
        </td>
    </tr>
</table>

When you click Next, you'll be prompted for a location to save it. Also, you could enable "Create a Git repository".

Select your application's Xcode project, then your application target, then select "Build Phases". Open "Link Binary With Libraries" and click the “+” icon.
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_3.png" alt="Create new project">
        </td>
    </tr>
</table>

Click the button "Add Other..." and select "AnyChart-iOS.xcodeproj".
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_4.png" alt="Create new project">
        </td>
    </tr>
</table>

<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_5.png" alt="Create new project">
        </td>
    </tr>
</table>

After that click the “+” icon again and now you could add "AnyChart_iOS.framework".
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_6.png" alt="Create new project">
        </td>
    </tr>
</table>

Go to the "Main.storyboard" and set "AnyChartView" in custom class for your View.
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_7.png" alt="Create new project">
        </td>
    </tr>
</table>

Now click on the "Assistant editor" (two intesected circles at the top) and connect your AnyChartView to the ViewController. To do that, press and hold down the CTRL key while you drag your AnyChartView to the ViewController. Name it as "anyChartView".
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_8.png" alt="Create new project">
        </td>
    </tr>
</table>

Go to the ViewController and make sure you have import "AnyChart_iOS" at the top of your ViewController. Add code in the "viewDidLoad" method. For example, if you want to create simple pie chart:
```swift
let chart = AnyChart.pie()

let data: Array<DataEntry> = [
    ValueDataEntry(x: "Apples", value: 6371664)
    ValueDataEntry(x: "Pears", value: 789622)
    ValueDataEntry(x: "Bananas", value: 7216301)
    ValueDataEntry(x: "Grapes", value: 1486621)
    ValueDataEntry(x: "Oranges", value: 1200000)
]
chart.data(data: data)

chart.title(settings: "Fruits imported in 2015 (in kg)")

anyChartView.setChart(chart: chart)
```
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_9.png" alt="Create new project">
        </td>
    </tr>
</table>

Run your project.
<table>
    <tr>
        <td>
            <h3 align="center">Create new project</h3>
            <hr>          
            <img src="https://github.com/AnyChart/AnyChart-iOS/blob/master/img/create_project_10.png" alt="Create new project">
        </td>
    </tr>
</table>