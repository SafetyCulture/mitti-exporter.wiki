The iAuditor Exporter can export the following organization-related data sets:
* [Sites](#Sites): Lists the sites in your organization.
* [Users](#Users): Lists the users in your organization.
* [Groups](#Groups): Lists the groups in your organization.
* [Group users](#Group-users): Lists the users for each group.
* [Activity log events](#Activity-log-events): Lists the organisation history of activity log events.
* [Issues](#Issues): List the issues in your organization.

***

### Sites

| Column          | Description                                                                                              | Example                            | SQL data type |
|-----------------|----------------------------------------------------------------------------------------------------------|------------------------------------|---------------|
| site_id         | The unique identifier of a site.                                                                         | `location_000f85e9...2eb97a8b`     | `string`      |
| name            | The [name](https://help.safetyculture.com/en_us/1423900755-SyITRvtNP) of a site.                         | `Surry Hills`                      | `string`      |
| creator_id      | The unique identifier of a site creator.                                                                 | `user_f9a117f8...6a733b3a`         | `string`      |
| organisation_id | The unique identifier of the iAuditor organization.                                                      | `role_e07b6ac0...182f65d9`         | `string`      |
| exported_at     | The date and time the sites data set table was exported via the iAuditor Exporter in the local timezone. | `2021-03-04T13:06:29.599871+11:00` | `datetime`    |
| deleted         | The indicator for whether a site has been deleted or not.                                                | `TRUE` or `FALSE`                  | `boolean`     |

### Users

| Column       | Description                                                                                                                                                     | Example                            | SQL data type |
|--------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|---------------|
| user_id      | The unique identifier of a user.                                                                                                                                | `user_4dc2e6b1...f0898faa`         | `string`      |
| organisation | The unique identifier of the iAuditor organization.                                                                                                             | `role_e07b6ac0...182f65d9`         | `string`      |
| email        | The account email address of a user.                                                                                                                            | `support@safetyculture.com`        | `string`      |
| firstname    | The first name of a user.                                                                                                                                       | `Jack`                             | `string`      |
| lastname     | The last name of a user.                                                                                                                                        | `Han`                              | `string`      |
| active       | The indicator for whether a user is active or not.                                                                                                              | `TRUE` or `FALSE`                  | `boolean`     |
| last_seen_at | The date and time the user was last seen (within 20 minutes). **NOTE this will only display if the user has accessed iAuditor after the 12th of October 2021**. | `2021-03-04T13:06:29.599871+11:00` | `datetime`    |
| exported_at  | The date and time the users data set table was exported via the iAuditor Exporter in the local timezone.                                                        | `2021-03-04T13:06:29.599871+11:00` | `datetime`    |

### Groups

| Column          | Description                                                                                               | Example                            | SQL data type |
|-----------------|-----------------------------------------------------------------------------------------------------------|------------------------------------|---------------|
| group_id        | The unique identifier of a group.                                                                         | `role_00168391...f0898faa`         | `string`      |
| name            | The name of a group.                                                                                      | `Product Team`                     | `string`      |
| organisation_id | The unique identifier of the iAuditor organization.                                                       | `role_e07b6ac0...182f65d9`         | `string`      |
| exported_at     | The date and time the groups data set table was exported via the iAuditor Exporter in the local timezone. | `2021-03-04T13:06:29.599871+11:00` | `datetime`    |

### Group users

| Column          | Description                                                                                                                                                                                                                                             | Example                            | SQL data type |
|-----------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|------------------------------------|---------------|
| user_id         | The unique identifier of a user. Filter by a user to see which groups they're part of. You can refer to your [users data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#users) to find out each user's name. | `user_4dc2e6b1...f0898faa`         | `string`      |
| group_id        | The unique identifier of a group. Filter by a group to see which users it includes. You can refer to your [groups data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#groups) to find out each group's name. | `role_00168391...f0898faa`         | `string`      |
| organisation_id | The unique identifier of the iAuditor organization.                                                                                                                                                                                                     | `role_e07b6ac0...182f65d9`         | `string`      |
| exported_at     | The date and time the group users data set table was exported via the iAuditor Exporter in the local timezone.                                                                                                                                          | `2021-03-04T13:06:29.599871+11:00` | `datetime`    |

### Activity log events

| Column          | Description                                                                                                                                                                                      | Example                                                                                                                                                                                     | SQL data type |
|-----------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------|
| id              | The unique identifier of the activity event                                                                                                                                                      | `4dc2e6b1...f0898faa`                                                                                                                                                                       | `string`      |
| event_at        | Timestamp of when the event took place                                                                                                                                                           | `2021-03-04T13:06:29.599871+11:00`                                                                                                                                                          | `datetime`    |
| type            | Type of the event that took place, refer to [Organisation History events](https://safetyculture.atlassian.net/wiki/spaces/BI/pages/2577891826/Organisation+History+events) for more information. | `mullet.accepted_invite`                                                                                                                                                                    | `string`      |
| user_id         | Unique identifier of the user that triggered the event                                                                                                                                           | `user_4dc2e6b1...f0898faa`                                                                                                                                                                  | `string`      |
| organisation_id | The organisation of which the event happened in                                                                                                                                                  | `role_00168391...f0898faa`                                                                                                                                                                  | `string`      |
| client_class    | Client class represents the device type, [full list of client class](https://github.com/SafetyCulture/soter/blob/master/config_defaults.js)                                                      | `sc_Web`                                                                                                                                                                                    | `string`      |
| agent           | User's agent refers to the application, operating system, vendor and/or version of the user agent.                                                                                               | `Mozilla/5.0 (platform; rv:geckoversion) Gecko/geckotrail Firefox/firefoxversion`                                                                                                           | `string`      |
| metadata        | Custom metadata of the event. [Full list of metadata for different types of events](https://safetyculture.atlassian.net/wiki/spaces/BI/pages/2577891826/Organisation+History+events).            | `{"assignee_id": "user_f75e9fbcb5ae41ab8e527386deeb9096","removed_user_id": "user_d8fd86d6020a4778b5126c0b463e6371","role_id": "role_0f1e2f46980f43189bc6105f6d1738aa","role_type": "org"}` | `json object` |
| remote_ip       | The IP address of the user that triggered event.                                                                                                                                                 | `220.244.53.1`                                                                                                                                                                              | `string`      |
| initiator       | The type of initiator that triggered the event. [More information](https://safetyculture.atlassian.net/wiki/spaces/BI/pages/2577891826/Organisation+History+events).                             | `INITIATOR_USER`                                                                                                                                                                            | `string`      |


### Issues

| Column              | Description                                                                  | Example                            | SQL data type   |
|---------------------|------------------------------------------------------------------------------|------------------------------------|-----------------|
| id                  | The unique identifier of an issue.                                           | `23b3c639-...-1b3180a6f11d`        | `string`        |
| title               | The title of an issue.                                                       | `Water on the floor`               | `string`        |
| description         | The description of an issue.                                                 | `there is a spill on the corridor` | `string`        |
| creator_id          | The unique identifier of the issue's creator.                                | `23b3c639-...-1b3180a6f11d`        | `string`        |
| creator_user_name   | The username of the issue's creator.                                         | `John D.`                          | `string`        |
| created_at          | The date and time an issue was created in Coordinated Universal Time (UTC).  | `2021-03-03T10:48:25.064Z`         | `datetime`      |
| due_at              | The date and time an issue is due at in Coordinated Universal Time (UTC).    | `2021-03-03T10:48:25.064Z`         | `datetime`      |
| priority            | The selected priority of an issue.                                           | `LOW` or `MEDIUM` or `HIGH`        | `string`        |
| status              | The status of an issue.                                                      | `Open` or `Resolved`               | `string`        |
| template_id         | The unique identifier of an issue's relevant inspection template.            | `23b3c639-...-1b3180a6f11d`        | `string`        |
| inspection_id       | The unique identifier of an issue's relevant inspection.                     | `23b3c639-...-1b3180a6f11d`        | `string`        |
| inspection_name     | The inspection name.                                                         | `Has the issue been resolved?`     | `string`        |
| site_id             | The unique identifier of an issue's selected site.                           | `23b3c639-...-1b3180a6f11d`        | `string`        |
| site_name           | The name of the issue's selected site.                                       | `Central station`                  | `string`        |
| location_name       | The issue's location name.                                                   | `123 George St`                    | `string`        |
| category_id         | The unique identifier of an issue's category.                                | `23b3c639-...-1b3180a6f11d`        | `string`        |
| category_label      | The name of the category.                                                    | `Hazard`                           | `string`        |

