## Available export options

The iAuditor Exporter can export the following data sets from your organization:

> All data sets apart from `inspection report` and `inspection JSON` can be exported to CSV and SQL.

| Data set                                                                                                              | Description                                                                            | Format value           |
|-----------------------------------------------------------------------------------------------------------------------|----------------------------------------------------------------------------------------|------------------------|
| Inspection report                                                                                                     | Exports the inspection reports you have access to.                                     | `PDF` and/or `WORD`    |
| Inspection JSON                                                                                                       | Exports the inspections you have access to in JSON format.                             | N/A                    |
| Inspections                                                                                                           | Lists the inspections you have access to.                                              | `inspections`          |
| Inspection items                                                                                                      | Exports the inspection data you have access to.                                        | `inspection_items`     |
| Templates                                                                                                             | Lists templates you have access to.                                                    | `templates`            |
| Template permissions                                                                                                  | Lists the access level users and/or groups have over each template you have access to. | `template_permissions` |
| Sites                                                                                                                 | Lists the sites in your organization.                                                  | `sites`                |
| Users (requires the ["User Management" permission](https://help.safetyculture.com/en_us/1064273113-Hyv7g_tVv))        | Lists the users in your organization.                                                  | `users`                |
| Groups (requires the ["Group Management" permission](https://help.safetyculture.com/en_us/1064273113-Hyv7g_tVv))      | Lists the groups in your organization.                                                 | `groups`               |
| Group users (requires the ["Group Management" permission](https://help.safetyculture.com/en_us/1064273113-Hyv7g_tVv)) | Lists the users for each group.                                                        | `group_users`          |
| Schedules                                                                                                             | Lists the schedules you have access to.                                                | `schedules`            |
| Schedule assignees                                                                                                    | Lists the assignees for each schedule you have access to.                              | `schedule_assignees`   |
| Schedule occurences                                                                                                   | Lists the completion history for schedules you have access to.                         | `schedule_occurences`  |
| Actions (requires the ["Data Access" permission](https://help.safetyculture.com/en_us/1064470038-SynTJdtEw))          | Lists the actions in your organization.                                                | `actions`              |
| Action assignees (requires the ["Data Access" permission](https://help.safetyculture.com/en_us/1064470038-SynTJdtEw)) | Lists the assignees for each action.                                                   | `action_assignees`     |
| Issues                                                                                                                | List the issues in your organization.                                                                       | `issues`               |

The format keys can be used to specify the data set tables to export. If you want to see the schema for each data set for CSV and SQL exports, run the following command line:<br>`/.iauditor-exporter schema`

You can also [check out each data set](https://github.com/SafetyCulture/iauditor-exporter/wiki/Understand-the-data) in detail to understand what each column's data means.

Please note that by default, the iAuditor Exporter exports all available data sets for CSV and SQL exports. However, you can [customize the `export.tables` field in the configuration file](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter#configuration-options) to specify what you want to export.

## Export data

Each time you run an export, remember to navigate to the directory or folder where you stored the iAuditor Exporter. Learn how to change directory or folder using command lines on [Windows](https://docs.microsoft.com/windows-server/administration/windows-commands/cd) and [macOS](https://github.com/0nn0/terminal-mac-cheatsheet#core-commands).

If you encounter an error when running the iAuditor Exporter, you may be able to [refer to the error code and message](https://github.com/SafetyCulture/iauditor-exporter/wiki/Errors) to resolve the error yourself.

> If you've made a mistake in the configuration file and want to reset your exports, you can delete the "export" folder in the iAuditor Exporter directory, then export again.

### Export to CSV and SQL

* Run the following command line to export data to CSV:<br>`./iauditor-exporter csv`
* Run the following command line to export data to SQL:<br>`./iauditor-exporter sql`

If you want to export inspection media as well, [update the flag for `export.media` to `true` in the configuration file](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter#configuration-options). Alternatively, you can export with media by supplying the media flag in the command line. For example:
* **CSV**: `./iauditor-exporter csv --export-media`
* **SQL**: `./iauditor-exporter sql --export-media`

### Export to PDF and Word

Please note that the format needs to be specified in the [configuration file](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter#configuration-options).

Run the following command line to export inspection reports:<br>`./iauditor-exporter report`

Alternatively, you can export inspection reports to PDF or Word by supplying the format flag in the command line. Please note that both format flags need to be entered in uppercase: `PDF` and `WORD`. For example:
* **PDF**: `./iauditor-exporter report --format PDF`
* **Word**: `./iauditor-exporter report --format WORD`

### Export to JSON

Run the following command line to export inspection JSON:<br>`./iauditor-exporter inspection-json`
