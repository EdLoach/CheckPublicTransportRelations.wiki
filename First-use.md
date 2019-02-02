When running for the first time, first go into Options, Settings:

[[images/1-OptionsSettings.PNG|Settings Form]]
 
You will need to enter your TNDS username and password, and the local path where you want to download the files to.
You probably won’t want to use any of the default locations, provided as an example, so click the … button to the right of the location dropdown to define a new location. Clicking Add creates a new entry based on the Tendring (Essex) – BBox entry:

[[images/2-AddLocation.PNG|Add Location]]
 
Getting the Overpass queries correct is the hard bit, which is why examples have been provided that work. Note that the timeout for Colchester Data has been increased to 35 seconds in the defaults, but I have had to increase this in use to 45 after mapping more routes.

For these instructions I will base my new location on the Maldon (Essex) district boundary, which is based on relation https://www.openstreetmap.org/relation/1551151 - unlike the Tendring and Colchester examples this has council_name=Maldon District Council so I will clear the bounding box field and set the Stops query to:

`[out:json][timeout:25];area[council_name="Maldon District Council"]->.a;(node(area.a)["naptan:AtcoCode"][!"railway"];);out;>;out skel qt;`

and the Data query to:

`[out:json][timeout:35];area[council_name="Maldon District Council"]->.a;((node(area.a)["naptan:AtcoCode"][!"railway"];);<<;)->.b;relation.b["route"!="bus"];(._;>>;);out;`

After entering the queries against the new entry click Save to close the locations form. Pick the newly defined location in the dropdown box, then click Save to close the Settings form. Note: I have now added Maldon to the defaults.
The next step is to download all the bus stops, using “File, Refresh Bus Stops in Area”. This uses Overpass to get all the stops based on the BusStops query defined against the location. It finds them based on nodes within the area which have the naptan:AtcoCode tag which don’t have a railway tag. The naptan:AtcoCode is required for matching to the TNDS and NaPTAN data, where as highway=bus_stop wasn’t always added to CUStomary (or HAR – Hail and Ride) type stops, which is why it has been used in the query. If bus stops in your area haven’t got that tag they will need adding as you go along. The other tag I add is naptan:NaptanCode which is the reference generally used on timetables to get information about the stop when you’re at it (where this is actually on the bus stop sign it tends to also end up in the ref value). When the refresh continues the number downloaded and the date of download are displayed:

[[images/3-downloadeddetails.PNG|Add Location]]
 
The results are stored in a .json file in the application’s data folder, so they can be loaded when the application starts so you don’t need to refresh from OpenStreetMap every time you load the application. New stops are rare and are more likely to be added when you’re checking bus route changes than mappers happening across them, so you are most likely to use the Refresh Bus Stops in Area again when you either switch areas, or when you add stops yourself.
 
At this stage the NaPTAN data hasn’t been downloaded, so do that next using “File, NaPTAN Stops Download”. This downloads the data from NaPTAN to the data folder you specified in the Settings screen, and is used to find additional stop details by AtcoCode.
 
The matching rules are hardcoded to expand some of the NaPTAN abbreviations based on those found locally. Longer terms these rules might need making configurable in some way. Report any issues encountered.
Note that the date of stops download was updated too. 
Clicking the node id will use JOSM remote control to load and zoom to the node.
Before we can get much further we will need to download the Traveline National Data Set (TNDS) using “File, Download TNDS…” – this downloads a number of files from their ftp site to the folder specified in the Settings form. It doesn’t delete the files that were already there, so clicking Cancel will complete the download of the currently downloading file and leave you with a mixed set of .zip files.

[[images/6-tndsdownload.PNG|TNDS download]]
 
Once we know what bus stops are in our area and we have the TNDS zips downloaded we can use “File, Extract Local Routes…” to work out which of the routes in the TNDS zips pass anywhere through our area (this is done by making a Hashset of OSM AtcoCodes, a Hashset of each route’s AtcoCodes and seeing if there is any intersection). If a service has any route variant that passes through our area then it is extracted to a subfolder of the download folder based on the date of extract (this was because I was considering some method of comparing the new extract to the previous extract to find file changes rather than having to read them all in and try matching to OSM data – currently I don’t plan to do this as even if the TNDS data hasn’t changed the OSM data might have done).
Note if you change area and re-extract routes on the same day as for a different area, then this subfolder will have its contents cleared of .xml files before extracting begins.
The Extract Local Routes progress form has two progress bars. The top shows how many of the TNDS zips have been checked, and the lower how far through the current file the check has got:
 
 [[images/7-tndsextract.PNG|TNDS download]]

The TNDS files aren’t all the same size, so some take longer than others (which is why a second progress bar was added- an alternative would have been to scan all zips first to calculate the total number of routes to check and do a single bar based on that).
We still need to download the OSM data for our area using Overpass to try and match the TNDS and OSM data. I think perhaps a digression here to discuss my terminology in case it is non-standard is perhaps wise.
A bus route can have lots of different route variants. To try and make this easier to talk about I try and talk about a bus service (e.g. Hedingham Omnibuses 7) and its routes, which are the different route variants it takes. The bus service then is the equivalent of the route_master OSM Public Transport v2 relation, and each route variant is a route relation. A service might just have one route variant in which case the OSM wiki suggests the route_master relation isn’t required, but I would advise adding one anyway firstly so this utility can match it to OSM and secondly in case the service gains a second route variant over time.
So, use “File, Get OSM Data…” to download the data within the area. This uses the Data Overpass query defined for the selected location. I think the example above finds routes that are within the defined area, recurses up to find the route_masters, then down to get the ways and nodes, but it was achieved using quite a bit of trial and error so I’m not entirely sure it is what I wanted. I had originally tried to recurse up from the bus stops, but this didn’t seem to give the results I was after.

If you switch to the “Stops” tab now, you will see the downloaded stops:
[[images/5-downloadedmatches.PNG|Matched stops]]

At this stage we should have 
•	the TNDS tab showing all the extracted services
[[images/8-tnds.PNG|Extracted services]] 
•	the OSM tab showing the OSM route masters and their number of route variants
[[images/9-osm.PNG|OSM Route Masters]]  
•	the Services tab showing matched services followed by unmatched services
[[images/10-services.PNG|Services]]  
•	the Routes tab doing the same for individual route variants:
[[images/11-routes.PNG|Routes]]  
•	the Routes From/To tab showing OSM routes, their from and to relation tags and the first and last stop
[[images/12-routesfromto.PNG|From and To]]  
•	and the Stops tab we looked at earlier.
Various of the tabs have check-boxes at the bottom to hide the full mapped services or routes to see what still needs checking/updating/adding.
I would normally next start by loading JOSM and using Overpass download to get the existing PTv2 data using something like

`[out:xml][timeout:35];area[council_name="Maldon District Council"]->.a;((node(area.a)["naptan:AtcoCode"][!"railway"];);<<;)->.b;relation.b["route"!="bus"];(._;>>;);out meta;`

which of course depends on the location you defined earlier. If I am looking at routes in an area which hasn’t been fully updated to the v2 format I’d then download the bus station areas in major towns within the area to see what v1 (or undefined) routes might need updating to v2, or I can’t see an obvious bus station, some selected areas with bus stops surrounding the centre. Doing this for various places in the Maldon district showed me:
[[images/12-maldoneg.PNG|From and To]] 

Those that show “route” and incomplete are route relations that aren’t on v2, so I would normally re-use that relation id as the new route_master and add route relations to it. But this is meant to be about using the validation application, not about how to map. So we’ll look at an unmatched route example from Tendring district:
Use ctrl-click to select one OSM row and one TNDS row – this then allows you to compare stops on the right:
[[images/15-unmatchedroutes2.PNG|From and To]] 
 
In this instance, the 118 route used to start at Church Hill (OSM data) but now starts at Church (TNDS) with the second stop as Church Hill. If you have JOSM running you can double-click on the TNDS AtcoCode to use Overpass to download that bus stop into the data (note: if a name for the stop is visible at the bottom if it already in the dataset. Instead you can click once on the AtcoCode, Ctrl-C to copy it, Alt-Tab to JOSM, Ctrl-F to find, Ctrl-V to paste the AtcoCode and then Enter to search – be careful here when JOSM find box either autocompletes and adds characters to the end of your search, or your stop happens to be a partial match where other stops exist with a longer AtcoCode which matches at the start.
Note: Roles platform_entry_only and platform_exit_only were new to me when I started writing this application, and I found them in the wiki when wondering what a stop_entry_only node someone had added to a relation was. I personally don’t care about adding the nodes where buses stop – I kind of assume they’ll stop on the main road that is part of the route relation where it passes the bus stop (platform) node. I map the TNDS activity codes pickUp, pickUpAndSetDown, and setDown to platform_entry_only, platform and platform_exit_only for matching purposes.
