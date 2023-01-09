## User Schema
* Schema Name: `User`
* MongoDB Database Collection Name: `users`
* Description: Collection of User to use authentication mechanism and role assignment

| Sr No | Field Name | Type | Required | Unique | Max Length | Min Length | Description
|----------|----------|----------|----------|----------|----------|----------|----------|
| 1 | firstName | string | string |
| 2 | lastName | string | string |
| 3 | email | string | string |

## User Master Schema
* Schema Name: `User Master`
* MongoDB Database Collection Name: `usermasters`
* Description: Contains the Master data and relational data of a user in the KaraFi Application.

| Sr No | Field Name | Type | Required | Unique | Max Length | Min Length | Description
|----------|----------|----------|----------|----------|----------|----------|----------|
| 1 | firstName | string | string |
| 2 | lastName | string | string |
| 3 | email | string | string |
