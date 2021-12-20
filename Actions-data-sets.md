The iAuditor Exporter can export the following action-related data sets:
* [Actions](#Actions): Lists the actions in your organization.
* [Action assignees](#Action-assignees): Lists the assignees for each action.

***

### Actions

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|action_id|The unique identifier of an action.|`23b3c639-...-1b3180a6f11d`|`string`|
|title|The title of an action.|`Further training required`|`string`|
|description|The description of an action.|`John requires further training, please book a time with the admin.`|`string`|
|site_id|The unique identifier of an action's selected site. You can refer to your [sites data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#sites) to find out each site's label.|`location_000f85e9...2eb97a8b`|`string`|
|priority|The selected priority of an action.|`LOW` or `MEDIUM` or `HIGH`|`string`|
|status|The status of an action.|`TODO` or `IN_PROGRESS` or `COMPLETE` or `CANNOT_DO`|`string`|
|due_date|The date and time of an action's selected due date in Coordinated Universal Time (UTC).|`2021-03-15T12:58:23.011Z`|`datetime`|
|created_at|The date and time an action was created in Coordinated Universal Time (UTC).|`2021-03-03T10:48:25.064Z`|`datetime`|
|modified_at|The date and time an action was last modified in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the actions data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|creator_user_id|The unique identifier of an action's creator.|`user_4dc2e6b1...f0898faa`|`string`|
|creator_user_name|The username of an action's creator.|`Jack Han`|`string`|
|template_id|The unique identifier of an action's relevant inspection template.|`template_71614857...02eb3130`|`string`|
|audit_id|The unique identifier of an action's relevant inspection.|`audit_a5450a00...8c301490`|`string`|
|audit_title|The [name or title](https://help.safetyculture.com/en_us/1064470069-Sk8Bf_YVD) of an action's relevant inspection.|`3 Mar 2021 / Jack Han`|`string`|
|audit_item_id|The unique identifier of an action's relevant question item.|`079f6f6b-...-3ec5941a7491`|`string`|
|audit_item_label|The label of an action's relevant question item.|`Does the Hand Sanitizer contain at least 60% alcohol content?`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|completed_at|The date and time an action was completed in Coordinated Universal Time (UTC). |`2021-02-02T04:31:48.287Z`|`datetime`|


### Action assignees

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|id|The unique identifiers of an action and its assignee, separated by an underscore (`_`).|`23b3c639-...-1b3180a6f11d_user`<br>`_f9a117f8...6a733b3a`|`string`|
|action_id|The unique identifier of an action.|`23b3c639-...-1b3180a6f11d`|`string`|
|assignee_id|The unique identifier or email of an action's assignee.|`user_f9a117f8...6a733b3a`|`string`|
|type|The type of an action's assignee.|`user` or `email`|`string`|
|name|The name or email of an action's assignee.|`John Smith`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|modified_at|The date and time an action was last modified in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the action assignees data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
