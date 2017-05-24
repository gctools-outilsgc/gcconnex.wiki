**Added Indexes**

|name| Table  | Additional Indexe Columns |
| ------------- | ------------- | ------------- |
|enabled_2| entities  | 1. enabled  |
||  | 2. subtype  |
||  | 3. site_guid  |
||  | 4. type  |
||||
|sort| entities  | 1. type  |
||  | 2. site_guid  |
||  | 3. enabled  |
||  | 4. guid  |
||||
|type_2| entities  | 1. type  |
||  | 2. subtype  |
||  | 3. site_guid  |
||||
|type_3| entities  | 1. type  |
||  | 2. enabled  |
||  | 3. site_guid  |

**Removed Indexes**

|name| Table  | Additional Indexe Columns |
| ------------- | ------------- | ------------- |
|access_id| entities  | 1. access_id  |