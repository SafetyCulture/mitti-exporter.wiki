The iAuditor Exporter can export the following organization-related data sets:
* [Sites](#Sites): Lists the sites in your organization.
* [Users](#Users): Lists the users in your organization.
* [Groups](#Groups): Lists the groups in your organization.
* [Group users](#Group-users): Lists the users for each group.

***

### Sites

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|site_id|The unique identifier of a site.|`location_000f85e9...2eb97a8b`|`string`|
|name|The [name](https://help.safetyculture.com/en_us/1423900755-SyITRvtNP) of a site.|`Surry Hills`|`string`|
|creator_id|The unique identifier of a site creator.|`user_f9a117f8...6a733b3a`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|exported_at|The date and time the sites data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|deleted|The indicator for whether a site has been deleted or not.|`TRUE` or `FALSE`|`boolean`|

### Users

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|user_id|The unique identifier of a user.|`user_4dc2e6b1...f0898faa`|`string`|
|organisation|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|email|The account email address of a user.|`support@safetyculture.com`|`string`|
|firstname|The first name of a user.|`Jack`|`string`|
|lastname|The last name of a user.|`Han`|`string`|
|active|The indicator for whether a user is active or not.|`TRUE` or `FALSE`|`boolean`|
|last_seen_at|The date and time the user was last seen (within 20 minutes). **NOTE this will only display if the user has accessed iAuditor after the 12th of October 2021**.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|exported_at|The date and time the users data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|

### Groups

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|group_id|The unique identifier of a group.|`role_00168391...f0898faa`|`string`|
|name|The name of a group.|`Product Team`|`string`|
|exported_at|The date and time the groups data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|

### Group users

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|user_id|The unique identifier of a user. Filter by a user to see which groups they're part of. You can refer to your [users data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#users) to find out each user's name.|`user_4dc2e6b1...f0898faa`|`string`|
|group_id|The unique identifier of a group. Filter by a group to see which users it includes. You can refer to your [groups data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#groups) to find out each group's name.|`role_00168391...f0898faa`|`string`|
|exported_at|The date and time the group users data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
