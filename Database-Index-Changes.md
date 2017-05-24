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

**Removed Indexes**

| Table |name | Additional Indexe Columns |
| ------------- | ------------- | ------------- |
| entities |access_id | 1. access_id  |