## User
* Schema Name: `User`
* MongoDB Database Collection Name: `users`
* Description: Collection of User to use authentication mechanism and role assignment

<div class="table-wrapper" markdown="block">

| Sr No | Field Name | Type | Required | Unique | Min Length | Max Length | Description
|----------|----------|:----------:|:----------:|:----------:|:----------:|:----------:|----------|
| 1 | email | string | :white_check_mark: | ✅ | - | - | Authenticated user's login name and primary email |
| 2 | password | string | :white_check_mark: | ❌ | 8 | 32 | Login Password for authentication |
| 4 | role | string | :white_check_mark: | ❌ | 0 | 32 | User's role name in KaraFi, user for authorization |
| 5 | roleId | object | :white_check_mark: | ❌ | - | - | Object of Role assigned to user |
| 6 | emailVerified | boolean | :white_check_mark: | ❌ | - | - | Boolean to check if the user has email verified |
| 7 | token | string | ❌  | ✅ | - | - | JWT bearer token for logged in user | 
| 8 | resetPasswordToken | string | ❌ | ✅ | - | - | Reset password token |
| 9 | resetPasswordExpires | datetime | ❌ | ❌ | - | - | Expiry date of magic URL to reset password |
| 10 | userMaster | object | :white_check_mark: | ✅ | - | - | Object of master data of the user |

</div>

## Role
* Schema Name: `Role`
* MongoDB Database Collection Name: `roles`
* Description: Collection of user roles for authorization in KaraFi

| Sr No | Field Name | Type | Required | Unique | Max Length | Min Length | Description
|----------|----------|----------|----------|----------|----------|----------|----------|
| 1 | firstName | string | string |
| 2 | lastName | string | string |
| 3 | email | string | string |

## User Master
* Schema Name: `User Master`
* MongoDB Database Collection Name: `usermasters`
* Description: Contains the Master data and relational data of a user in the KaraFi Application.

| Sr No | Field Name | Type | Required | Unique | Max Length | Min Length | Description
|----------|----------|----------|----------|----------|----------|----------|----------|
| 1 | firstName | string | string |
| 2 | lastName | string | string |
| 3 | email | string | string |
