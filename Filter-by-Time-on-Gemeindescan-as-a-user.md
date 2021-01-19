***
Epic: As a user, I want to apply a temporal filter on the data within a datapackage.
***

### Description
This first research should show two things:
1. what are the possibilities of implementation in Gemeindescan & who big is the workload.
2. on the side of the user experience, it should be defined how many possibilities different representations should exist

### Results:
#### Implementation
Based on [leaflet](https://leafletjs.com/), several extensions can filter time information in real-time on the map. 2 Different approaches: A geometry in GeoJSON is described either with one point in time or a time range with a start and end time. Depending on the situation, the slider then has to select either a timer range or a point in time.

Furthermore, a distinction should be made between continuous data and discrete data.
The first image shows the intuitive time slider. 
![continuously](https://raw.githubusercontent.com/Brieden/trash/main/continuously.gif)
The second one shows a time series with a smaller number of points in time. This representation also has its advantages. These discrete points in time can also contain elements of other categories.
![categorys](https://raw.githubusercontent.com/Brieden/trash/main/categorys.gif)

### User Experience:
This additional function allows users to explore the data in a further dimension dynamically. The points in time should be viewed as independent. It is also essential that a snapshot still represents a finished document and that the user does not have to adjust many controls first to get its insides.

### First draft:
Work density of the BFS data generated with the new dataflow-pipeline. With only eight years / eight categories, the data is not particularly continuous. A presentation with categories instead of a slider would be more clear.
[https://brieden.github.io/Leaflet-timeline-Example-of-temporal-GeoData/ZH_Work_Density_Chronology.html](https://brieden.github.io/Leaflet-timeline-Example-of-temporal-GeoData/ZH_Work_Density_Chronology.html)