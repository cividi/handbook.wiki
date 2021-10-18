Triggerable pipeline is reausable workflow pipeline which run any data analysis. We split data logic and flow management, through frictionless and Prefect (respectively).   

![](https://github.com/cividi/handbook/blob/main/images/Architecture.png)

Aim: as an analyst I want to give parameters to pipeline ({name: recipe_name, parameters: recipe_parameters}) to workflow runner (Prefect workflow) and as output I want to notify where on dføur is my analysis.   

![](https://github.com/cividi/handbook/blob/main/images/trigerable_pipeline.png)

### Example: POI Pipeline

Workflow's Tasks:  
1. Parse parameters  
  - input sanitation  
  - parameters JSON String -> python dictionary  
2. Fetch recipe  
  - fetch recipe based on `name`.yaml from disk  
  - returns recipe string  
3. Validate recipe  
  - input validation against recipe schema  
  - fail based on valid/invalid  
4. Parse recipe  
  - jinja template rendering merging recipe and parameters  
  - returns the rendered recipe  
5. Data Pipeline   
  - run Pipeline()  
  - return transformed Package  
(5b. GeomCol  
  - create `_geom` column  
  - create `luucy_category` from other "categories")  
6. Extract and validate Package  
  - validate target.task
  - unpack resources inside data package
7. Store package 
 - store at dføur
(8. Notify requester
  - sent e-mail to requester with link to the analysis)

To dive into to writing cusotm Plugins and Steps, it is strongly recommended to look into [Frictionless repository](https://github.com/frictionlessdata/frictionless-py).

How source code is organized (currently, recipes should be store elsewhere):
```bash
.
└── src
    ├── frictionless_osm.py
    ├── frictionless_poi_steps.py
    ├── recipes
    │   ├── poi.txt
    │   └── poi.yml
    ├── tasks.py
    └── triggerable-pipeline.py
```

### Recipe
This file serves to validate whether input parameters are valid:

`poi.yaml` :
```yaml
schema:
  fields:
    - name: area 
      type: string
    - name: categories
      type: array
```

This file serves as validation of requested data and it contains transformations steps (pipeline) with corresponding metadata:

`poi.txt` :
```
tasks:
  - type: package
    steps:
      - code: resource-transform
        name: data
        steps:
          - code: table-normalize
    source:
        name: poi
        title: poi-{{ slug_area }}
        description: "POIs from OpenStreetMap"
        sources:
          - path: "https://overpass.osm.ch"
            title: "Overpass API"
        licenses:
          - title: MIT
            name: MIT
            path: https://opensource.org/licenses/MIT
        resources:
          - path: "https://overpass.osm.ch"
            name: data
            format: osm
            schema:
              fields:
                - name: '@lat'
                  type: number
                - name: '@lon'
                  type: number
                - name: amenity
                  type: string
                - name: tourism
                  type: string
                - name: leisure
                  type: string
                - name: shop
                  type: string
                - name: name
                  type: string
                - name: description
                  type: string
                - name: opening_hours
                  type: string
                - name: website
                  type: string
                - name: wheelchair
                  type: string
              missingValues: ["", np.nan, "NaN"]
            dialect:
              area: {{area}}
              category: {% for categ in categories %}
                - {{ categ }} {% endfor %}
```

One can notice `format: osm`. This is not standard format of frictionless data --> custom plugin (OsmPlugin()). `OsmPlugin()` can be found in `018-Innotour` project repo, or `setzkasten`.

