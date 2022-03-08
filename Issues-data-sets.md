The iAuditor Exporter can export the following issues data sets:
* [Issues](#Issues): Lists the issues in your organization.

## Issues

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
