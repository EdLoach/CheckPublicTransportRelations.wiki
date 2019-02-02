I try and use these rules:

* If Naptan Status = "del" and naptan:verified=no then delete the stop.
* If Naptan Status = "del" and naptan:BusStopType is anything other than MKD (marked) and there is no physically_present=yes tag then delete the node.
* If Naptan Status = "del" and naptan:BusStopType or physically_present=yes indicates a marked stop, add naptan:Status=del to node and add an OSM note to get a local mapper to see if it has been removed. If names differ move node name to old_name put naptan name in name field and add to the OSM note to check name when checking present. 
* If Naptan Status isn't "del" and naptan:verified=no then update name and type if they differ
* If Naptan Status isn't "del" but physically_present = yes, then update type if needed. If names differ move node name to old_name put naptan name in name field and add to the OSM note to check name when checking present. 

When surveying stop notes from above rules, first see [the OSM wiki notes from the original NaPTAN import](https://wiki.openstreetmap.org/wiki/NaPTAN/Surveying_and_Merging_NaPTAN_and_OSM_data), then consider the points below:

* If old_name is still on the stop when surveyed then move the naptan name to not:name and move old_name back to name. 
* If a bus stop is physically present for any naptan:BusStopType other than MKD, add physically_present=yes
* If a bus stop is not physically present for any naptan:BusStopType other than MKD remove highway=bus_stop (if present)
* Delete naptan:verified=no if present
* Check for things like shelter=yes, timetable_case=yes, kerb=raised, waste_basket=yes, bench=yes and layby=yes - note if the waste_basket and bench aren't physically part of the shelter or on the bus stop pole then they can be mapped as separate nodes.
