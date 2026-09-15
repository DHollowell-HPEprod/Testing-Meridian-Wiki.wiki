# Local Search (iOS)

This article describes how to show points of interest near the user’s location using the iOS SDK. The underlying [Local Search API](Local-Search-4403484899991) has some limitations you should understand before using it in your application.

### Use Local Search

You can use the [MRLocalSearch](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRLocalSearch.html), [MRLocalSearchRequest](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRLocalSearchRequest.html), [MRPlacemarkResponse](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRPlacemarkResponse.html), [MRPlacemarkResult](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRPlacemarkResult.html) classes to find points of interest near the user’s location. Combine these classes with [MRLocationManager](http://files.meridianapps.com/meridian-ios-sdk/docs-6.0.0/Classes/MRLocationManager.html) to provide a location and its nearby placemarks.

> For best performance, limit local search results to 20 or less.

``` objc
- (void)findNearbyCafe {
    MRLocalSearchRequest *request = [MRLocalSearchRequest new];
    request.app = self.appKey;
    request.location = self.locationManager.location;
    request.transportType = MRDirectionsTransportTypeWalking;
    request.naturalLanguageQuery = @"Cafe";
    request.limit = 20;

    MRLocalSearch *search = [[MRLocalSearch alloc] initWithRequest:request];
    [self.search startWithCompletionHandler:^(MRPlacemarkResponse *response, NSError *error) {
        if (response) {
            for (MRPlacemarkResult *result in response.results)
                NSLog(@"%@ is %f seconds away",
                    result.placemark.name, result.expectedTravelTime);

        } else if (error) {
            NSLog(@"Error loading search results: %@", error.localizedDescription);
        }
    }];
}
```
