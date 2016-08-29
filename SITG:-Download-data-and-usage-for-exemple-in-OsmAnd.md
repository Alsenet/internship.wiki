Some of the data of the STIG can be downloaded under their «OpenData» Conditions.

They can be found in the [Catalogue](http://ge.ch/sitg/sitg_catalog) or on the [Map](https://www.etat.ge.ch/geoportail/pro/) which has links to the catalogue.

The data can be accessed as, for example, csv or KML. I will use the KML format on this page.

Once you have download the the data from the website unzip it, inside you will find 2 pdf documents one is the conditions of use, the other explanation about the data. You will also find a file contain the date of the extracted data and finaly a file ending in .kmz which is the actual data.

The .kmz file can be shown on different maps such as Marble.

To transform them to a other format you can to use (kmz files have to be unziped first to get kml files) `gpsbabel` for example into an osm file: 

     gpsbabel -i kml -f my_places.kml -f my_places2.kml -o osm,tagnd="man_made:survey_point",created_by=SITG -F my_places.osm 

For OsmAsd make shure the tag 

If you want to copy it to osmand you have to use [OsmAndMapCreator](http://download.osmand.net/latest-night-build/). Download the one with version number, unzip it and execute `OsmAndMapCreator.sh`.
select a work directory  and chose the `.osm` to convert it to `.obf`.

Place the `.obf` in the OsmAnd map folder (something like /storage/0000/Android/data/net.osmand.plus/files) and enjoy the data on the map…
