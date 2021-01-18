***
Epic: As a user, I want to apply a temporal filter on the data within a datapackage.
***

### Description
This first research should show two things:
1. what are the possibilities of implementation in Gemeindescan & who big is the workload.
2. on the side of the user experience it should be defined how many possibilities different representations should exist

### Results:
#### Implementation
Based on [leaflet](https://leafletjs.com/), there are several extensions that can filter time information in real-time on the map. There are different approaches: A geometry in GeoJSON is described either by a point in time or a time period with a start and end time. Depending on the situation, the slider then has to select either a timer range or a point in time...