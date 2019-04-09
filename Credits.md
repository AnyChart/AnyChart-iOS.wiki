## Overview

Credits is a single object shown as a watermark in the right bottom corner of any chart. It consists of four elements: text, tooltip (alt), URL and picture. If you want to customize any part of credits placed in your chart, you can purchase a license at [AnyChart Website](https://www.anychart.com/buy/).

### Text
Credits text can be changed by using ```text(text: String)``` method:

```swift
chart.credits().text(text: "Company")
```

### Tooltip

The tooltip is shown when credits have hovered. It can be adjusted with ```alt(text: String)``` method.

```swift
chart.credits().alt(text: "Custom tooltip")
```

### URL

Credits act as a link. By default it references to [AnyChart Site](https://www.anychart.com/). You can change it using ```url(url: String)``` method.

```swift
chart.credits().url(url: "https://www.anychart.com/buy/")
```

### Logo

Logo picture can be adjusted as well. Use ```logoSrc(logoSrc: String)``` method to set custom image.

```swift
chart.credits().logoSrc("https://static.anychart.com/images/github.png")
```

### Disable

To disable credits just put this in your code, but remember: it will work only if you have a license key.

```swift
chart.credits().enabled(enabled: false)
```

### License

When you purchase a license to AnyChart 8 you receive an access to your customer area and a license key. AnyChart trial is fully functional, but you are limited in the ways you can use trial version and you may not remove credits from the charts. To register your copy and enable credits removal put this in your code:

```swift
anyChartView.setLicenseKey(key: "YOUR_LICENSE_KEY")
```

To purchase a license proceed to [Buy AnyChart page](https://www.anychart.com/buy/).