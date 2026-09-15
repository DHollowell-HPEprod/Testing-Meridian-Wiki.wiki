# Asset Tag Label API

*This article builds on topics discussed in the [REST API](REST-API-360039670174) article. Please review that article first.*

### REST Resources

You can use the Asset Tags API under Locations endpoint to get all of the Asset Tag Labels info for a specific location ID. The Labels info (label ID & name) is listed under each asset tag:

    https://edit.meridianapps.com/api/locations/{location_id}/asset-beacons

You can get information on a specific Asset Tag Label using its asset tag label ID:

    https://edit.meridianapps.com/api/locations/{location_id}/beacons-tags/{label_id}

### Label Field Reference

Here are descriptions of the fields returned by the Asset Tag Label API endpoint.

[TABLE]
