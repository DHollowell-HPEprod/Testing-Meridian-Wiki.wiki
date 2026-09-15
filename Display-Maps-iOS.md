# Display Maps (iOS)

This article describes how to display maps using the iOS SDK.

### Display Maps

[MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) includes a self-contained interface for maps and directions. This makes it unnecessary for you to create your own maps interface. Initialize [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) with a valid [MREditorKey](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MREditorKey.html) to get started.

``` objc
    MREditorKey *mapKey = [MREditorKey keyForMap:@"5668600916475904" app:@"5809862863224832"]; // Meridian Portland Office
    MRMapViewController *mapController = [MRMapViewController new];
    mapController.mapView.mapKey = mapKey;
```

[MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) hosts an [MRMapView](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapView.html) and adopts the [MRMapViewDelegate](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewDelegate.html) protocol, which handles the basic tasks delegated by [MRMapView](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapView.html).
