# Transition from MRMapView to MRMapViewController (iOS)

[MRMapView’s](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapView.html) delegate is removed from SDK 7.0.0 version onwards. It's recommend using MRMapViewController rather than using [MRMapView](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapView.html) directly. All of the [MRMapViewDelegate](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Protocols/MRMapViewDelegate.html) functions are accessible via [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html).

This can be achieved by one of the following approaches depends on your map view implementation:

**1. Full screen map view**

Create a subclass from [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html)

``` text
class MapViewController: MRMapViewController {
    convenience init() {
        self.init(nibName:nil, bundle:nil)
        mapView.mapKey = MREditorKey(forMap: "5638404075159552", app: “5468665088573440") // Meridian Portland Office
    }
}
```

**2. Embedded map view( In the case that you don't want to make the map full screen)**

Create an instance of [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) and make it a subViewController of your custom viewController

       // Create an instance of MRMapViewController and map container view as class properties
          var mapViewContainer: UIView!
          var mapViewController: MRMapViewController!

          // Build the map view that will be embedded
            mapViewContainer = UIView()
            mapViewContainer.translatesAutoresizingMaskIntoConstraints = false
            view.addSubview(mapViewContainer)

            mapViewController = MRMapViewController(editorKey: MREditorKey(forMap: MSExampleHost.mapID(), app: MSExampleHost.appID()))
            mapViewController.view.translatesAutoresizingMaskIntoConstraints = false
            mapViewContainer.addSubview(mapViewController.view)

            // Add layout
            mapViewContainer.topAnchor.constraint(equalTo: view.topAnchor).isActive = true
            mapViewContainer.leftAnchor.constraint(equalTo: view.leftAnchor).isActive = true
            mapViewContainer.rightAnchor.constraint(equalTo: view.rightAnchor).isActive = true
            mapViewContainer.heightAnchor.constraint(equalToConstant: 400).isActive = true

            mapViewController.view.topAnchor.constraint(equalTo: mapViewContainer.topAnchor).isActive = true
            mapViewController.view.leadingAnchor.constraint(equalTo: mapViewContainer.leadingAnchor).isActive = true
            mapViewController.view.trailingAnchor.constraint(equalTo: mapViewContainer.trailingAnchor).isActive = true
            mapViewController.view.bottomAnchor.constraint(equalTo: mapViewContainer.bottomAnchor).isActive = true

**3. Use MRMapViewDelegate functions**

[MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) implements all [MRMapViewDelegate](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Protocols/MRMapViewDelegate.html) methods.  Override them in your subclass to add extra [MRMapViewDelegate](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Protocols/MRMapViewDelegate.html) functionality

``` text
class DelegateViewController: MRMapViewController {
    convenience init() {
        self.init(nibName:nil, bundle:nil)
        mapView.mapKey = MREditorKey(forMap: "5638404075159552" , app: “5468665088573440")
    }

 // MARK: - MRMapViewDelegate
  override func mapPickerDidPick(_ map: MRMap) {
        super.mapPickerDidPick(map)
       // Add your customization here
    }

    override func mapViewWillStartLoadingMap(_ mapView: MRMapView) {
        super.mapViewWillStartLoadingMap(mapView)
       // Add your customization here
    }
}
```

The Samples application packaged with the SDK has examples of the above cases. 

- MSMapViewController - shows how to subclass [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html).
- MSEmbeddedMapViewController - shows how use an instance of [MRMapViewController](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRMapViewController.html) as a subViewController of a custom viewController.
- MSDelegateViewController - shows how to use [MRMapViewDelegate](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Protocols/MRMapViewDelegate.html) methods.
