## Explore: ogrinfo

### List layers

```sh
ogrinfo "WFS:https://geodienste.ch/db/av_0/deu?SERVICE=WFS&REQUEST=GetCapabilities" "ms:LCSFC" -spat 2738097 1251677 2741587 1253608 -so
```

## Get/Transform: ogr2ogr

### Download Features into GeoJSON file

```sh
ogr2ogr -f GeoJSON Downloads/test.geojson "WFS:https://geodienste.ch/db/av_0/deu?SERVICE=WFS&REQUEST=GetCapabilities" "ms:LCSFC" -spat 2738097 1251677 2741587 1253608
```