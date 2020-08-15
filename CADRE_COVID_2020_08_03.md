# Data
                                
## CORD-MAG mapping table
- /N/project/rcsc/raw_data/mag-2020-07-29/CORD-19-08-03-map/CORD-19-MAG-Inst-Full.csv

It contains all columns in /N/project/rcsc/raw_data/2020_08_06/metadata.csv plus the following additional columns:

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| pmcAuthors            | Author information from pmc full text scans |
| pmcAffiliation 	| Affiliation information from pmc full text scans (mostly empty) |
| pdfAuthors           	| Author information from pdf full text scans 	|
| pdfAffiliation       	| Affiliation information from pmc full text scans (might have department info) |
| MAGids       	        | MAGid for recorresponding CORD-19 paper, might have multiple matches|
| authorids       	| MAG authorIDs for recorresponding CORD-19 paper, delaminated list|
| authorOrders       	| MAG author orders for recorresponding authors (matched with authorids, affiliationids), delaminated list|
| affiliationids       	| MAG affiliationIDs for recorresponding CORD-19 paper, one for each author, delaminated list|
| affiliationNames     	| MAG affiliationNames for recorresponding CORD-19 paper, one for each author, delaminated list|
| Latitudes       	| MAG Latitudes for recorresponding MAG affiliation, delaminated list|
| Longitudes       	| MAG Longitudes for recorresponding MAG affiliation, delaminated list|
| GRIDids       	| GRIDids for recorresponding MAG affiliation, delaminated list|

## MAG affiliation table
- /N/project/rcsc/raw_data/mag-2020-07-29/CORD-19-08-03-map/MAGInstTable.csv

affiliationID	displayName	normalizedName	wiki	paperTotal	citationTotal	Latitude	Longitude	GRIDid

It contains additioanl information for MAG insititutions, with the following columns:

| Column|Description|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------|
| affiliationID         | MAG affiliationIDs, mapped to affiliationids of the CORD-MAG mapping table |
| displayName 	        | MAG affiliation displayName |
| normalizedName        | MAG affiliation normalizedName |
| wiki                  | MAG affiliation wikipedia link |
| paperTotal            | MAG affiliation paper count in all of MAG |
| citationTotal         | MAG affiliation citation count in all of MAG |
| Latitude       	| MAG Latitude for recorresponding MAG affiliation |
| Longitude       	| MAG Longitude for recorresponding MAG affiliation |
| GRIDid         	| GRIDids for recorresponding MAG affiliation |