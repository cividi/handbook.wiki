The accessibility of green spaces was calculated for a project for the city of Wittenbach. For the scenario case, additional streets and city parks were considered to calculate the accessibility. 
Even though [Valhalla](https://github.com/valhalla/valhalla) works very well with OSM, but I could not modify the OSM for the scenario case so that Valhalla could work with it. It appears that Valhalla needs data published by the OSM server. With slight modifications of the road network, errors like: "Detected unsorted input data" occurred when starting Valhalla. Therefore Grace Hopper was used, which had no problems with edited OSM data. Unfortunately, there is no many-to-many matrix calculation as with Valhalla, which means that the computing time for routing from 1500 to 160 positions has been extended from half a minute to 30 minutes.

Software: 
- graphopper 3.0
- java 1.8.0_291
- osmium (osmium-tool 1.13.1-1)
- JOSM 17833

## How to get GraphHopper running?
1. get app and config file:
    - ``wget https://graphhopper.com/public/releases/graphhopper-web-3.0.jar https://raw.githubusercontent.com/graphhopper/graphhopper/3.x/config-example.yml``
2. get osm file:
    - ``wget https://download.geofabrik.de/europe/switzerland-latest.osm.pbf``
3. add pedestrian to the config as a profile:
    - add at line 53:<br>
    ``    - name: foot`` <br>
    ``      vehicle: foot``<br>
    ``      weighting: fastest``
    - add at line 72:<br>
    ``    - profile: foot`` <br>
4. start service:
    - ``java -Ddw.graphhopper.datareader.file=switzerland-latest.osm.pbf -jar *.jar server config-example.yml``
    
## How to edit OSM-Data for a scenario?
In the case of Wittenbach:
1. get swiss OSM file:
    - ``wget https://download.geofabrik.de/europe/switzerland-latest.osm.pbf``
2. Cut the OSM file into a smaller part so that JOSM can read it. 
    - the file size should not exceed 50 MB.
    - ``osmium extract -b 9.32,47.4,9.46,47.52 Switzerland-latest.osm.pbf --overwrite -o wtb.osm.pbf`` 
3. edit the OSM road network with JSON as the scenario you would like it to analyze.
    - Open the cutted OSM file in JSON; (Open Geojson file with the new roads as an overlay for the alignment); Edit the network with the editing tools like ``Draw nodes``; Save the file

## Use GraphHopper with the modified OSM-Data
1. Change API-server-Port if needed. If you want to run the unmodified GraphHopper service in addition to the modified GraphHopper service, you have to put one of the two services on a new port. You can define the port in the configuration file in line 188. 
    - If you change the config or the input file after the last GraphHopper run: you have to delete the ``graph-cache`` folder
    - run service: ``java -Ddw.graphhopper.datareader.file=wtb.osm.pbf -jar *.jar server config-example.yml``
    