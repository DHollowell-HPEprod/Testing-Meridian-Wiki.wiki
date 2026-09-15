# Display Maps (Android)

This article describes how to display maps using the Android SDK.

### Display Maps

You can use [MapFragment](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapFragment.html) to provide a self-contained interface for maps and directions. Simply initialize the fragment with a valid [EditorKey](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/editor/EditorKey.html):

``` java
    // Create a key representing your app in the Meridian Editor.
    EditorKey appKey = new EditorKey("5809862863224832");

    // Create a key representing a map in the Meridian Editor.
    EditorKey mapKey = EditorKey.forMap("5668600916475904", appKey.getId());

    MapFragment mapFragment = new MapFragment.Builder().setMapKey(mapKey).build();
```

[MapFragment](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapFragment.html) hosts a [MapView](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.html) and implements the [MapView.MapViewListener](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.MapEventListener.html) interface, handling the basic tasks delegated by [MapView](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.html).

You can also use [MapView](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.html) directly in your own activity or fragment, optionally implementing methods defined by the [MapView.MapViewListener](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.MapEventListener.html) interface so that your activity can respond to [MapView](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/MapView.html) events.

Call the [setMapKey()](http://files.meridianapps.com/meridian-android-sdk/docs-latest/com/arubanetworks/meridian/maps/directions/DirectionsDestination.MapPoint.html#setMapKey(com.arubanetworks.meridian.editor.EditorKey)) method to choose the map to display.

**NOTE:** We strongly advise using **MapFragment** whenever possible. If you decide to use a **MapView** independently, you must always pass your activity’s pause/resume/destroy events to the **MapView** to ensure resources are managed properly.

``` java
    // Using pause/resume/destroy events with a MapView in your activity

    private MapView mapView;

    @Override
    protected void onCreate(Bundle savedInstanceState) {
        super.onCreate(savedInstanceState);

        EditorKey appKey = new EditorKey("5809862863224832");
        mapView = new MapView(this);
        mapView.setAppKey(appKey);

        // If you want to handle MapView events
        mapView.setMapEventListener(this);

        // Set the map to load
        mapView.setMapKey(EditorKey.forMap("5668600916475904", appKey.getId()));

        // Assume myLayout is this activity's root view
        myLayout.addView(mapView);
    }

    @Override
    protected void onResume() {
        super.onResume();

        // MapView needs to know when its host activity is resumed
        mapView.onResume();
    }

    @Override
    protected void onPause() {
        super.onPause();

        // MapView needs to know when its host activity is paused
        mapView.onPause();
    }

    @Override
    protected void onDestroy() {
        super.onDestroy();

        // MapView needs to know when its host activity is destroyed (SDK 4.7.0 and above)
        mapView.onDestroy();
    }
```
