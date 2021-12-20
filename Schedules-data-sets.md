The iAuditor Exporter can export the following schedule-related data sets:
* [Schedules](#Schedules): Lists the schedules you have access to.
* [Schedule assignees](#Schedule-assignees): Lists the assignees for each schedule you have access to.
* [Schedule occurrences](#Schedule-occurrences): Lists the completion history for schedules you have access to.

***

### Schedules

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|schedule_id|The unique identifier of a schedule.|`scheduleitem_0079fb74...0f57642d`|`string`|
|description|The title of a schedule.|`Every 2 Weeks - Site Safety Reporting - General Population`|`string`|
|reccurence|The recurrence settings of a schedule.|`INTERVAL=2;FREQ=WEEKLY;DTSTART=20210125T090000Z`<br>`;BYDAY=MO`for every 2 weeks on Monday starting from<br>25 Jan 2021 at 9 AM|`string`|
|duration|The recurrence duration of a schedule. In other words, how long each schedule repeat stays available.|`P1M10D20H` for one month, 10 days, and 20 hours|`string`|
|modified_at|The date and time a schedule was last modified in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the schedules data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|from_date|The start date of a schedule in Coordinated Universal Time (UTC).|`2021-02-18T05:00:00Z`|`datetime`|
|to_date|The end date of a schedule in Coordinated Universal Time (UTC). Please note that this only applies to one-off schedules.|`2021-02-18T17:00:00Z`|`datetime`|
|start_time_hour|The hour value of a schedule's start time.|`8` for 8 AM|`string`|
|start_time_minute|The minute value of a schedule's start time.|`30` for the 30th minute within an hour|`string`|
|all_must_complete|The indicator for whether a schedule must be completed by all assignees or not.|`TRUE` or `FALSE`|`boolean`|
|status|The status of a schedule.|`FINISHED` or `ACTIVE` or `PAUSED`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|timezone|The timezone of a schedule, based on the [tz database](https://www.iana.org/time-zones).|`Australia/Sydney`|`string`|
|can_late_submit|The indicator for whether a schedule allows inspection submissions past the due date or not.|`TRUE` or `FALSE`|`boolean`|
|site_id|The unique identifier of a schedule's selected site. You can refer to your [sites data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#sites) to find out each site's label.|`role_00168391...f0898faa`|`string`|
|template_id|The unique identifier of a schedule's selected template.|`template_71614857...02eb3130	`|`string`|
|creator_user_id|The unique identifier of a schedule's creator. You can refer to your [users data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#users) to find out each user's name.|`user_4dc2e6b1...f0898faa`|`string`|


### Schedule assignees

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|id|The unique identifiers of a schedule and the assignee, separated by an underscore (`_`).|`scheduleitem_0079fb74...60f57642d_role`<br>`_be253c91...8e03d62e`|`string`|
|schedule_id|The unique identifier of a schedule. You can refer to your [schedules data set table](#Schedules) to find out each schedule's title.|`scheduleitem_0079fb74...0f57642d`|`string`|
|assignee_id|The unique identifier of a group or user.|`role_00168391...f0898faa`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|type|The type of an assignee.|`user` or `role`|`string`|
|name|The name of a group or user.|`Site Managers`|`string`|
|exported_at|The date and time the schedule assignees data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|

### Schedule occurrences

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|id|The unique identifiers of a schedule and its recurrence, as well as assignee, separated by underscores (`_`).|`scheduleitem_a5a8eb66...393a5e2e_occurrence`<br>`_1612256400000_user_36fbcd13...fb2cad28`|`string`|
|schedule_id|The unique identifier of a schedule. You can refer to your [schedules data set table](#Schedules) to find out each schedule's title.|`scheduleitem_0079fb74...0f57642d`|`string`|
|occurrence_id|The unique identifier of a schedule recurrence.|`occurrence_1612256400000`|`string`|
|template_id|The unique identifier of a schedule's selected template.|`template_71614857...02eb3130	`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|start_time|The date and time a schedule recurrence was started in Coordinated Universal Time (UTC).|`2021-02-02T22:00:00Z`|`datetime`|
|due_time|The date and time a schedule recurrence was due in Coordinated Universal Time (UTC).|`2021-02-02T22:00:00Z`|`datetime`|
|miss_time|The date and time a schedule recurrence was missed or became past due in Coordinated Universal Time (UTC). Please note that data prior to September 2020 are not available.|`2021-02-02T22:00:00Z`|`datetime`|
|occurrence_status|The status of a schedule recurrence.|`TODO` or `MISSED` or `COMPLETE` or `LATE_COMPLETE`|`string`|
|audit_id|The unique identifier of an inspection. This is only relevant for recurrences that have late inspection submissions.|`audit_a5450a00...8c301490`|`string`|
|completed_at|The date and time a schedule recurrence was completed in Coordinated Universal Time (UTC). Please note a recurrence is only completes when the due date time has lapsed for all users across different timezones and late inspections have been submitted.|`2021-02-02T04:31:48.287Z`|`datetime`|
|exported_at|The date and time the schedule occurrences data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|user_id|The unique identifier of a user.|`user_4dc2e6b1...f0898faa	`|`string`|
|assignee_status|The status of an assignee's schedule completion.|`TODO` or `MISSED` or `COMPLETE` or `LATE_COMPLETE`|`string`|
