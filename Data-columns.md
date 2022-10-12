The data columns listed in each data set's table are in the same order they appear in the CSV and SQL outputs.

> Keep in mind that the data is designed to be pivoted so don't be put off if the files appear unusual or confusing in a spreadsheet reader.

The following chart details the relationship between the available data sets:

![iauditor-data-export-relations-transparent](https://user-images.githubusercontent.com/54574999/178381095-fd506d33-9e86-4af0-9bd7-7758f5219288.png)

***

## Data sets

* **[Inspections](https://github.com/SafetyCulture/iauditor-exporter/wiki/Inspections-data-sets)**
  * [Inspections](https://github.com/SafetyCulture/iauditor-exporter/wiki/Inspections-data-sets#Inspections)
  * [Inspection items](https://github.com/SafetyCulture/iauditor-exporter/wiki/Inspections-data-sets#Inspection-Items)
* **[Templates](https://github.com/SafetyCulture/iauditor-exporter/wiki/Templates-data-sets)**
  * [Templates](https://github.com/SafetyCulture/iauditor-exporter/wiki/Templates-data-sets#Templates)
  * [Template permissions](https://github.com/SafetyCulture/iauditor-exporter/wiki/Templates-data-sets#Template-permissions)
* **[Organization](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets)**
  * [Sites](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Sites)
  * [Users](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Users)
  * [Groups](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Groups)
  * [Group users](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Group-users)
  * [Activity log events](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#activity-log-events)
* **[Schedules](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets)**
  * [Schedules](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedules)
  * [Schedule assignees](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedule-assignees)
  * [Schedule occurrences](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedule-occurrences)
* **[Actions](https://github.com/SafetyCulture/iauditor-exporter/wiki/Actions-data-sets)**
  * [Actions](https://github.com/SafetyCulture/iauditor-exporter/wiki/Actions-data-sets#Actions)
  * [Action assignees](https://github.com/SafetyCulture/iauditor-exporter/wiki/Actions-data-sets#Action-assignees)
* **[Issues](https://github.com/SafetyCulture/iauditor-exporter/wiki/Issues-data-sets)**
  * [Issues](https://github.com/SafetyCulture/iauditor-exporter/wiki/Issues-data-sets#Issues)

## Data export APIs

All data sets can be accessed via the API directly without using the iAuditor Exporter. You can access these APIs in the same way as the iAuditor APIs. See our [API documentation](https://developer.safetyculture.io) for more information.

### General format

All data export APIs provide data in the following wrapper format:

```json
{
  "metadata": {
    "next_page": "/feed/inspections?limit=20&completed=both&archived=both&modified_after=2014-12-06T00%3A37%3A02.837Z",
    "remaining_records": 114642
  },
  "data": [
     {
      "id": "audit_8E2B1F3CB9C94D8792957F9F99E2E4BD",
      "name": "",
      "archived": true,
      "owner_name": "Joe Bloggs",
      "owner_id": "user_38336063a03611e3aaf5001b1118ce11",
      "author_name": "Joe Bloggs",
      "author_id": "user_38336063a03611e3aaf5001b1118ce11",
      "score": null,
      "max_score": 107,
      "score_percentage": null,
      "duration": 61,
      "template_id": "template_3FF54D8127644FE699C2914981E11BEF",
      "template_name": "General Workplace Inspection",
      "template_author": "Anonymous",
      "date_started": "2014-01-28T23:14:23.000Z",
      "date_completed": null,
      "date_modified": "2014-01-28T23:15:24.000Z",
      "created_at": "2014-01-28T23:14:23.000Z",
      "modified_at": "2014-01-28T23:14:23.000Z",
      "document_no": null,
      "prepared_by": null,
      "location": null,
      "conducted_on": "2014-01-28T23:14:23.000Z",
      "personnel": null,
      "client_site": null,
      "web_report_link": "https://app.safetyculture.io/report/audit/audit_8E2B1F3CB9C94D8792957F9F99E2E4BD"
    },
    {},
    {}
  ]
}
```

The `next_page` path MUST be used to fetch the next page of data. Do not construct this yourself as it's subject to change and may result in your exports failing in the future.

**`next_page` will be null when there are no more records fetch.**


See the following API usage example:
```js
async fetchInspections() {
  // Only fetch inspections that have been updated
  const lastModifiedAt = await store.getLastModifiedAt('inspections');

  let path = `/feed/inspections?modified_after=${lastModifiedAt.toISOString()}`

  while(path) {
    const response = await get(`https://api.safetyculture.io${path}`);
    await store.saveRows(response.data);

    // next_page will be null when there is no more data to be fetched
    path = response.metadata.next_page;
  }
}
```

### APIs

| API                          | Parameter                                                                                                                                                                                                                                                                                                                                                                                                                | Output schema                                                                                                             |
|------------------------------|--------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|
| `/feed/inspections`          | `modified_after`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`template`: List of template IDs  <br>`archived`: `both`, `true`: Archived, `false`: Active  <br>`completed`: `both`, `true`: Completed, `false`: Incomplete                                          | [Inspections](https://github.com/SafetyCulture/iauditor-exporter/wiki/Inspections-data-sets#Inspections)                  |
| `/feed/inspection_items`     | `modified_after`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`template`: List of template IDs  <br>`archived`: `both`, `true`: Archived, `false`: Active  <br>`completed`: `both`, `true`: Completed, `false`: Incomplete  <br>`include_inactive`: `true`, `false` | [Inspection items](https://github.com/SafetyCulture/iauditor-exporter/wiki/Inspections-data-sets#Inspection-Items)        |
| `/feed/templates`            | `modified_after` : [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`archived`: `both`, `true`: Archived, `false`: Active                                                                                                                                                | [Templates](https://github.com/SafetyCulture/iauditor-exporter/wiki/Templates-data-sets#Templates)                        |
| `/feed/template_permissions` | `modified_after` : [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`archived`: `both`, `true`: Archived, `false`: Active                                                                                                                                                | [Template permissions](https://github.com/SafetyCulture/iauditor-exporter/wiki/Templates-data-sets#Template-permissions)  |
| `/feed/sites`                | `include_deleted`: `true`, `false`  <br>`show_only_leaf_nodes`: `true`, `false`                                                                                                                                                                                                                                                                                                                                          | [Sites](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Sites)                             |
| `/feed/users`                | N/A                                                                                                                                                                                                                                                                                                                                                                                                                      | [Users](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Users)                             |
| `/feed/groups`               | N/A                                                                                                                                                                                                                                                                                                                                                                                                                      | [Groups](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Groups)                           |
| `/feed/group_users`          | N/A                                                                                                                                                                                                                                                                                                                                                                                                                      | [Group users](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#Group-users)                 |
| `/feed/schedules`            | `template`: List of template IDs                                                                                                                                                                                                                                                                                                                                                                                         | [Schedules](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedules)                        |
| `/feed/schedule_assignees`   | `template`: List of template IDs                                                                                                                                                                                                                                                                                                                                                                                         | [Schedule assignees](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedule-assignees)      |
| `/feed/schedule_occurrences` | `template`: List of template IDs                                                                                                                                                                                                                                                                                                                                                                                         | [Schedule occurrences](https://github.com/SafetyCulture/iauditor-exporter/wiki/Schedules-data-sets#Schedule-occurrences)  |
| `/feed/actions`              | `modified_after`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)  <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)                                                                                                                                                                                                            | [Actions](https://github.com/SafetyCulture/iauditor-exporter/wiki/Actions-data-sets#Actions)                              |
| `/feed/action_assignees`     | `modified_after`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)    <br>`modified_before`: [ISO-8601 formatted date](https://www.iso.org/iso-8601-date-and-time-format.html)                                                                                                                                                                                                          | [Action assignees](https://github.com/SafetyCulture/iauditor-exporter/wiki/Actions-data-sets#Action-assignees)            |
| `/feed/activity_log_events`. | N/A                                                                                                                                                                                                                                                                                                                                                                                                                      | [Activity log events](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#activity-log-events) |
| `/feed/issues`               | N/A                                                                                                                                                                                                                                                                                                                                                                                                                      | [Issues](https://github.com/SafetyCulture/iauditor-exporter/wiki/Issues-data-sets#Issues)                                 |
