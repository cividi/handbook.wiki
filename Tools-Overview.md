At cividi we are combining tools from the Open Web, Geospatial, [Frictionless Data](https://frictionlessdata.io) communities and ecosystems.

To do so we use the following tools and approaches for producing meaningful maps and data driven analysis.

### Local/Development Stage

- Large Datasets: SQL-Query on a local [SpatiaLite Database File](https://www.gaia-gis.it/fossil/libspatialite/index), e.g. for [BfS Datasets](https://github.com/cividi/handbook/wiki/Automation-of-BFS-based-maps)
- ETL Library:
  - Tool: [DataFlows](https://github.com/datahq/dataflows) Python Library by Datopian
  - Tutorial: [https://github.com/datahq/dataflows/blob/master/TUTORIAL.md](https://github.com/datahq/dataflows/blob/master/TUTORIAL.md)
  - Builtin Processors: [https://github.com/datahq/dataflows/blob/master/PROCESSORS.md](https://github.com/datahq/dataflows/blob/master/PROCESSORS.md)
  - Library, the `setzkasten` of [cividi processors](https://github.com/cividi/setzkasten)
- Local ETL Runner + declarative flows with YAML input:
  - Tool: [Datapackage Pipelines](https://github.com/frictionlessdata/datapackage-pipelines)
  - Documentation/Tutorial: [https://github.com/frictionlessdata/datapackage-pipelines](https://github.com/datahq/dataflows/blob/master/TUTORIAL.md)
    - List pipelines: `dpp`
    - Run a pipeline: `dpp run ./pipeline-name`
- Validation:
  - done automatically by DataFlows, for manually checks:
  - [frictionless-py](https://github.com/frictionlessdata/frictionless-py) with `frictionless validate`
  - [data-cli](https://github.com/datopian/data-cli) with `data validate`, *also interacts with DataHub.io API*
- Styling: 
  - [Key Mappings](https://hackmd.io/@n0rdlicht/HkaDNg_rL) for supported Geometry:
    - Polygons and LineStrings: GeoJSON with [Simple Styles](https://github.com/mapbox/simplestyle-spec/tree/master/1.1.0)
    - Circles: [Leaflet Circles](https://leafletjs.com/reference-1.7.1.html#circle)
  - Legend entries (`datapackage.views.spec.legend`): SVG based
- Output: [Snapshots](Snapshots) compatible with Gemeindescan
  - Currently via a custom [Snapshot Exporter](Snapshot-Exporter)
  - hopefully soon with official GeoJSON support in DataFlows and adjacent libraries

### Production

Currently under evaluation: [Pipeline Runner](Pipeline-Runner)