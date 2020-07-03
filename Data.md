# Data

## CORD-WOS mapping table
- /N/project/rcsc/shared_space/RCSCdata/cord/WOS-cord-mapping.csv

| Column               	| Description                                                                                                                               	|
|----------------------	|-------------------------------------------------------------------------------------------------------------------------------------------	|
| UID                  	| WoS Paper ID                                                                                                                              	|
| cord_paper_id:ref_id 	| "(paper id):(ref_id)", where paper id is the id of paper in the cord dataset. Ref id is the id of the reference, e.g., BIBREF0            	|
| confidence           	| Matching confidence. Range [0, 100]. >90: Nearly perfect match. >80: Weak match. Calculated by 0.9 * score_title_0 + 0.1 * score_author_0 	|
| score_title_0        	| Levenshtein distance similarity ratio for the titles                                                                                      	|
| score_author_0       	| Levenshtein distance similarity ratio for the author names                                                                                	|