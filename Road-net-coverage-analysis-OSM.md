To analyse the coverage of roads in km you can use a tool called [osm-lenght-2.pl](http://svn.openstreetmap.org/applications/utils/filter/osm-length/osm-length-2.pl) which can will calculate the kilometer number of roads in an .osm file.

To get one of these files you have to extract a part of the map to analyse for example in josm and save it. (or you can download it on a service like http://extract.bbbike.org/ or http://download.geofabrik.de/europe/switzerland.html.

To get only the content in exact boundaries (josm and others will only download in squares or in hand defined polygones) Download from http://download.geofabrik.de the .pbf of the region containing the boundary, then download a polygon of the boundary on http://polygons.openstreetmap.fr/?id=1685488. Finally run:

     osmosis --read-pbf file="./switzerland-latest.osm.pbf" --bounding-polygon file="geneve.poly" --write-xml file="geneve.osm"

Once downloaded just run osm-length-2.pl on the file it will give you a list similar to this(Canton de Genève 31.8.2016):

highway length sums (metres):
                  26269064m
service            1990559m
track              1322383m
residential        1167069m
unclassified        712312m
tertiary            553817m
footway             532667m
path                526446m
secondary           271478m
primary             178252m
pedestrian          169611m
cycleway            147802m
motorway            135885m
motorway_link        52301m
corridor             42405m
trunk                36418m
living_street        24360m
steps                12797m
primary_link         10385m
trunk_link            5196m
tertiary_link         5141m
raceway               3734m
secondary_link        3515m
bridleway             1970m
construction          1312m
platform               472m
proposed               414m
road                   244m
escape                 117m
TOTAL             34178141m
