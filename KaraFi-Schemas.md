## User
* Schema Name: `User`
* MongoDB Database Collection Name: `users`
* Description: Collection of User to use authentication mechanism and role assignment

| Sr No | Field Name | Type | Required | Unique | Min Length | Max Length | Description |
|----------|----------|:----------:|:----------:|:----------:|:----------:|:----------:|----------|
| 1 | email | string | :white_check_mark: | ✅ | - | - | _Authenticated user's login name and primary email_ |
| 2 | password | string | :white_check_mark: | ❌ | 8 | 32 | _Login Password for authentication_ |
| 4 | role | string | :white_check_mark: | ❌ | 1 | 32 | _User's role name in KaraFi, user for authorization_ |
| 5 | roleId | object | :white_check_mark: | ❌ | - | - | _Object of Role assigned to user_ |
| 6 | emailVerified | boolean | :white_check_mark: | ❌ | - | - | _Boolean to check if the user has email verified_ |
| 7 | token | string | ❌  | ✅ | - | - | _JWT bearer token for logged in user_ | 
| 8 | resetPasswordToken | string | ❌ | ✅ | - | - | _Reset password token_ |
| 9 | resetPasswordExpires | datetime | ❌ | ❌ | - | - | _Expiry date of magic URL to reset password_ |
| 10 | userMaster | object | :white_check_mark: | ✅ | - | - | _Object of master data of the user_ |

## Role
* Schema Name: `Role`
* MongoDB Database Collection Name: `roles`
* Description: Collection of user roles for authorization in KaraFi

| Sr No | Field Name | Type | Required | Unique | Min Length | Max Length | Description |
|----------|----------|:----------:|:----------:|:----------:|:----------:|:----------:|----------|
| 1 | name | string | ✅ | ✅ | 1 | 32 | _Name of Role_ |
| 2 | description | string | ❌ | ❌ | 1 | 256 | _Description of Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |

## User Master
* Schema Name: `User Master`
* MongoDB Database Collection Name: `usermasters`
* Description: Contains the Master data and relational data of a user in the KaraFi Application.

| Sr No | Field Name | Type | Required | Unique | Min Length | Max Length | Description |
|----------|----------|:----------:|:----------:|:----------:|:----------:|:----------:|----------|
| 1 | firstName | string | ✅ | ❌ | 1 | 32 |
| 2 | lastName | string | ✅ | ❌ | 1 | 32 | 
| 3 | email | string | ✅ | ✅ | - | - |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
| 3 | users | object array | - | - | - | - | _Array of ojects of user collection assigned to the Role_ |
