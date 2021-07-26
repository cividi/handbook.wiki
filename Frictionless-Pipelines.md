A scratch pad and investigation on common patterns for [Frictionless Pipelines](https://framework.frictionlessdata.io/docs/guides/transform-guide#transforming-pipeline).

## General Notions

A Frictionless Pipelines takes a Frictionless [`Resource`](https://specs.frictionlessdata.io/data-resource/) or [`Data Package`](https://specs.frictionlessdata.io/data-package/) and applies one or many transformation `Steps`. A step can either be one of the built in [library steps](https://framework.frictionlessdata.io/docs/guides/transform-steps) or a custom step function.

## To do

find easier ways, to
- dump a transformed package other than Package.to_zip()
- apply resource transformation steps to more than one resource, e.g. all the resources present or a subset

in general
- working with Packages instead of single Resources (-> more like Data Flows / Data Package Pipeline)

## Examples (might be in private repos)

- [MISS Import](https://github.com/cividi/008-GEK-Wittenbach/blob/main/notebooks/06-miss-od-import.ipynb)