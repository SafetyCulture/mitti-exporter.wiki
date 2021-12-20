The iAuditor Exporter can export the following template-related data sets:
* [Templates](#Templates): Lists templates you have access to.
* [Template permissions](#Template-permissions): Lists the access level users and/or groups have over each template you have access to.

***

### Templates

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|template_id|The unique identifier of a template.|`template_71614857...02eb3130`|`string`|
|archived|The indicator for whether a template is archived or not.|`TRUE` or `FALSE`|`boolean`|
|name|The name or title of a template.|`Health & Safety Inspection Report`|`string`|
|description|The description of a template.|`Use this weekly site safety inspection checklist to perform`<br>`an extensive inspection of a job site.Includes checks for`<br>`first aid facilities, fire prevention, emergencies, site security, PPE, etc.`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|owner_name|The username of a template's owner.|`Jack Han`|`string`|
|owner_id|The unique identifier of a template's owner.|`user_4dc2e6b1...f0898faa`|`string`|
|author_name|The username of a template' author.|`John Smith`|`string`|
|author_id|The unique identifier of a template's author.|`user_f9a117f8...6a733b3a`|`string`|
|created_at|The date and time a template was first synced or created on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T10:48:25.064Z`|`datetime`|
|modified_at|The date and time a template was last synced or modified on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the templates data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|

### Template permissions

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|permission_id|The unique identifiers a group or user and the template they have access to, as well as the [access level](https://help.safetyculture.com/en_us/1405190632-HJ450wKNv) they have over the template, separated by underscores (`_`).|`template_0000a080...3a026ee2_delete`<br>`_user_3a7dfb92...1ade8ced`|`string`|
|template_id|The unique identifier of a template.|`template_71614857...02eb3130`|`string`|
|permission|The permission or access level a group or user has over a template.|`view` or `edit` or `delete`|`string`|
|assignee_id|The unique identifier of a group or user. You can refer to your [groups](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#groups) or [users](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#users) data set table to find out each assignee's name.|`role_00168391...f0898faa`|`string`|
|assignee_type|The type of an assignee.|`user` or `role`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
