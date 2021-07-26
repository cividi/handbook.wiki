A scratch pad and investigation on common patterns for [Frictionless Pipelines](https://framework.frictionlessdata.io/docs/guides/transform-guide#transforming-pipeline).

## General Notions

A Frictionless Pipelines takes a Frictionless [`Resource`](https://specs.frictionlessdata.io/data-resource/) or [`Data Package`](https://specs.frictionlessdata.io/data-package/) and applies one or many transformation `Steps`. A step can either be one of the built in [library steps](https://framework.frictionlessdata.io/docs/guides/transform-steps) or a custom step function.

In python this looks something like this
```python
from frictionless import Package, transform, steps

target = transform(
    Package("datapackage.json"),  # load from a file based descriptor
    steps=[
        steps.resource_transform(name="main",steps=[  # apply steps to `main` resource
            steps.table_normalize(),
            steps.row_sort(field_names=["delta"]),
    ]
)

print(target.schema)
print(target.get_resource("main").read_rows())

```

The same pipeline can also be expressed declaratively as json/yaml in the following way:

```yaml
tasks:
  - type: package
    source: datapackage.json
    steps:
      - code: resource-transform
        name: main
        steps:
           - code: table-normalize
           - code: row-sort
             field_names:
               - delta
```

## To do

find easier ways, to
- dump a transformed package other than Package.to_zip()
- apply resource transformation steps to more than one resource, e.g. all the resources present or a subset

in general
- working with Packages instead of single Resources (-> more like Data Flows / Data Package Pipeline)

## Examples (might be in private repos)

- [MISS Import](https://github.com/cividi/008-GEK-Wittenbach/blob/main/notebooks/06-miss-od-import.ipynb)