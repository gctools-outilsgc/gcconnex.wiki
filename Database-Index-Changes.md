**Added Indexes**

|Table  | name| Additional Indexe Columns |
| ------------- | ------------- | ------------- |
| entities |enabled_2 | 1. enabled  |
||  | 2. subtype  |
||  | 3. site_guid  |
||  | 4. type  |
||||
| entities |sort | 1. type  |
||  | 2. site_guid  |
||  | 3. enabled  |
||  | 4. guid  |
||||
| entities |type_2 | 1. type  |
||  | 2. subtype  |
||  | 3. site_guid  |
||||
| entities |type_3 | 1. type  |
||  | 2. enabled  |
||  | 3. site_guid  |
||||
| entities | type_enabled | 1. type  |
|| Redundant? **REMOVED** | 2. enabled  |
||||
| entities | type_site_guid | 1. type  |
||  | 2. site_guid |
||||
| metadata | metapairs | 1. value_id|
||  | 2. name_id |
||||
| metadata | metapairs_plus | 1. entity_guid |
||  | 2. name_id |
||  | 3. value_id  |
||||
| metadata | name_access | 1. name_id |
||  | 2. access_id  |
||||
| objects_entity | fulltext_title | 1. title|
|| (fulltext) |  |
||||
| objects_entity | title_2 | 1. title|
|| (BTREE) | |
||||
| river | obj_tar_ena_post | 1. object_guid |
||  | 2. target_guid  |
||  | 3. enabled  |
||  | 4. posted |

**Removed Indexes**

| Table |name | Additional Indexe Columns |
| ------------- | ------------- | ------------- |
| entities | access_id | 1. access_id  |
| entities | type | 1. type  |
| entities | enabled | 1. enabled  |
||||
| metadata | value_id | 1. value_id  |
| metadata | entity_guid | 1. entity_guid  |
| metadata | access_id | 1. access_id  |