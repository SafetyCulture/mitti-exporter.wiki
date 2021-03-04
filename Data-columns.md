The data columns listed in each data set's table are in the same order they appear in the CSV and SQL outputs. All columns are of `String` type in SQL unless stated otherwise.

> Keep in mind that the data is designed to be pivoted so don't be put off if the files appear unusual or confusing in a spreadsheet reader.

***

## Data sets

* **[Inspections](#Inspections)**
  * [Inspections](#Inspections1)
  * [Inspection items](#Inspection-Items)
* **[Templates](#Templates)**
  * [Templates](#Templates1)
  * [Template permissions](#Template-permissions)
* **[Organization](#Organization)**
  * [Sites](#Sites)
  * [Users](#Users)
  * [Groups](#Groups)
  * [Group users](#Group-users)
* **[Schedules](#Schedules)**
  * [Schedules](#Schedules1)
  * [Schedule assignees](#Schedule-assignees)
  * [Schedule occurrences](#Schedule-occurrences)
* **[Actions](#Actions)**
  * [Actions](#Actions1)
  * [Action assignees](#Action-assignees)

***

## Inspections

### Inspections

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|

### Inspection items

## Templates

### Templates

### Template permissions

## Organization

### Sites

### Users

### Groups

### Group users

## Schedules

### Schedules

### Schedule assignees

### Schedule occurrences

## Actions

### Actions

### Action assignees



## SortingIndex

This column helps sort inspections into the order they're conducted in with a numerical index. The number runs from 1 up until the last question of an inspection, then resets for the next inspection.

To use this column for sorting, you need to first sort by `AuditID`, then by `SortingIndex`.

## ItemType

The data item type in each row, including the following possible values.

| Question types | Organizational elements | Repeat section-related elements |
| --- | --- | --- |
| `question`<br/>`list`<br/>`media`<br/>`signature`<br/>`slider`<br/>`text`<br/>`textsingle`<br/>`address`<br/>`checkbox`<br/>`datetime`<br/>`drawing` | `category`<br/>`section`<br/>`smartfield`<br/>`information` | `dynamicfield`<br/>`element`<br/>`primeelement` |

Please note that in some cases, the ItemType for an item may change if the question is modified.
* A `question` would become a `list` if the associated response set is updated meets the following conditions.
  * Has more than 5 responses.
  * At least one response has 30 or more characters.
* A `text` would become `textsingle` if the text answer item's format is updated from "Paragraph" to "Short answer".

## Label

The label of an item, including questions, sections, and pages.

If an item is reworded, newly conducted inspections will have the new labels, so please be mindful when filtering by the label.

## Response

The responses that were given to an inspection question item.

## Comment

The notes that are added to a question item. iAuditor allows users to add notes to questions as comments. Visualizations like Word Clouds may be a good choice with these or picking out keywords.

## MediaHypertextReference

The unique identifier of any media files that are attached to a question item. Each unique identifier or `media_id` is logged with the file extension, which can be used to reference the actual files as well if you've exported to media.

If you want to [make API calls](https://developer.safetyculture.io/#get-media) to the `media_id`, make sure to split the column first and remove the file extension.

## Latitude

The latitude coordinates of a location question item.

## Longitude

The longitude coordinates of a location question item.

## ItemScore

The score that was achieved for a question item.

SQL data type: `Float`

## ItemMaxScore

The maximum achievable score for a question item.

SQL data type: `Float`

## ItemScorePercentage

The score percentage achieved for a question item. The percentage is represented in full, so 100% is shown as 100. Depending on the tool you use, you may want to divide this column by 100 to render it as a percentage.

SQL data type: `Float`

## Mandatory

The indicator for whether a question item is mandatory or not. iAuditor allows users to mark a question item as mandatory so that it must be completed before the inspection can be marked as complete.

`True` indicates the question is mandatory and `False` indicates the question is not mandatory.

SQL data type: `Boolean`

## FailedResponse

The indicator for whether a question has received a failed response or not. iAuditor allows users to mark specific responses as failed responses so that it can be flagged for analytics purposes and more.

`True` indicates the response given is a failed response and `False` indicates the response given is not a failed response.

SQL data type: `Boolean`

## Inactive

The indicator for whether an item is inactive or not. This could include questions that are nested under [Logic fields](https://help.safetyculture.com/1063912808-Hyoj7dFEP), where question items that are nested would be inactive if the condition is not satisfied.

`True` indicates the item is inactive and `False` indicates the item is active.

SQL data type: `Boolean`

## ItemID

The unique identifier of an item, including questions, sections, and pages.

Please note that item IDs are unique within each inspection. The ID is inherited from the template, meaning questions can have the same item ID across inspections conducted from the same template.

SQL note: Forms part of the Primary Key in SQL.

## DatePK

The date, presented in the [Unix Epoch format](https://www.unixtimestamp.com/index.php), which is used as part of three primary key columns with `AuditID` and `ItemID`. Check out the [database model](https://github.com/jackihann/iauditor-exporter/wiki/Database-model#primary-keys) for more information.

Please note that this column is only present in the SQL output and is not required or included in the CSV output.

SQL note: Forms part of the Primary Key in SQL.

## ResponseID

The unique identifier of a response, either from a customer response set or a Global Response Set.

Please note that response IDs are unique within each inspection. If you want to track a particular response, we recommend that you track the ID as this avoids any issues should the response label ever be changed.

If you want to track a particular response, tracking the ID is usually more robust as it avoids any issues should someone rename a response.

## ParentID

The unique identifier of an item's parent item. All items, except for the top item, have a parent ID that indicates which item the current item proceeds.

Traversing the `ItemID` to `ParentID` chain can help make sense of how a particular inspection is conducted.

## AuditOwner

The name of the user who currently owns the inspection.

## AuditAuthor

The name of the user who originally started the inspection.

## AuditOwnerID

The unique identifier of the user who currently owns the inspection.

## AuditAuthorID

The unique identifier of the user who originally started the inspection.

## AuditName

The name or title of an inspection. You can [customize the inspection title format in iAuditor](https://help.safetyculture.com/1286768606-Sk1GuF4D).

## AuditScore

The score that was achieved for an inspection.

SQL data type: `Float`

## AuditMaxScore

The maximum achievable score for an inspection.

SQL data type: `Float`

## AuditScorePercentage

The score percentage achieved for an inspection. The percentage is represented in full, so 100% is shown as 100. Depending on the tool you use, you may want to divide this column by 100 to render it as a percentage.

SQL data type: `Float`

## AuditDuration

The time that was taken to conduct an inspection, recorded in seconds.

Please note that [inspection duration is only recorded on the iAuditor mobile app](https://help.safetyculture.com/1478688895-SJDXSvtVw).

## DateStarted

The date and time the inspection was created, presented in Coordinated Universal Time (UTC).

Keep in mind that this is the date and time the inspection was created in iAuditor. In most cases, this matches the date and time the inspection was started. However, this may sometimes appear different if an inspection was, for example, created via our public API, then subsequently edited and completed by a user. For this reason, we recommend that you use `ConductedOn` to track inspections' starting date and time.

## DateCompleted

The date and time the inspection was completed, presented in Coordinated Universal Time (UTC).

Keep in mind that a completed inspection can be completed again, which would update the date completed.

## DateModified

The date and time the inspection was last modified, presented in Coordinated Universal Time (UTC).

Keep in mind that the date modified updates whenever an inspection is edited.

## AuditID

The unique identifier of an inspection.

Audit IDs are unique across the entire iAuditor platform, not just your own organization, and cannot be changed.

SQL note: Forms part of the Primary Key in SQL.

## TemplateID

The unique identifier of a template.

Template IDs are unique across the entire iAuditor platform, not just your own organization, and cannot be changed.

## TemplateName

The name of the template that was used to conduct an inspection.

## TemplateAuthor

The name of the user who created the template.

## TemplateAuthorID

The unique identifier of the user who created the template.

## ItemCategory

The label of the parent section or page. A question item in a template can be nested inside either a section(`category`) or a page(`section`). For each question item in an inspection, you can traverse the `ItemID` to `ParentID` chain until you find an item type of either `category` or `section`.

This column can be incredibly useful for grouping data together. You may need to work with users who create templates to ensure questions are nested effectively to give the required `ItemCategory`.

## RepeatingSectionParentID

The item ID that all questions within a Repeat section(`dynamicfield`) have in common. iAuditor users can create [Repeat sections](https://help.safetyculture.com/1064043967-SJKkM_FNv) within templates, for scenarios where the same set of questions may need to be repeated and answered multiple times within a single inspection.

If you're working with Repeat sections, you may want to group the data in this column. This column appears blank for question items that are not part of Repeat sections.

## DocumentNo

The document number of an inspection. iAuditor users can [set up document numbers within templates](https://help.safetyculture.com/1064470069-Sk8Bf_YVD) to automatically generate incremental document numbers for each new inspection.

## ConductedOn

The date and time the inspection was started, presented in Coordinated Universal Time (UTC).

Keep in mind that this field assumes the template uses the **Inspection date** response type in the Title Page, which determines when an inspection is conducted. By default, this field auto-populates at the start of inspections with the current date and time. However, as this is a type of question, a user can select any date and time during an inspection.

SQL data type: `DateTime`

## PreparedBy

The name of the user who originally started the inspection.

Keep in mind that this field assumes the template uses the **Person** response type in the Title Page. By default, this field auto-populates at the start of inspections with the name of the inspection author. However, as this is a type of question, a user can type in any text during an inspection.

## Location

The location address and coordinates of an inspection.

Keep in mind that this field assumes the template uses the **Inspection location** response type in the Title Page. By default, this field auto-populates at the start of inspections with the current location of the device (location services permission required). However, as this is a type of question, a user can type in any address and coordinates during an inspection.

## Personnel

This is an old field from an older version of the iAuditor Template Editor. You may see data in this column if you're exporting data from an organization created before late-2019.

## ClientSite

This is an old field from an older version of the iAuditor Template Editor. You may see data in this column if you're exporting data from an organization created before late-2019.

## AuditSite

The selected site of an inspection. The [iAuditor Sites feature](https://support.safetyculture.com/team-management/add-sites-to-your-organization/) is a great way to group data.

Keep in mind that sites can be renamed by administrators, so the data can change in these scenarios.

## AuditArea

The area of an inspection's selected site. The [iAuditor Sites feature](https://support.safetyculture.com/team-management/add-sites-to-your-organization/) is a great way to group data.

## AuditRegion

The region of an inspection's selected site. The [iAuditor Sites feature](https://support.safetyculture.com/team-management/add-sites-to-your-organization/) is a great way to group data.

## Archived

The indicator for whether an inspection is archived or not.

Please note that archiving an inspection updates the inspection's `modified_at` timestamp, which sets the iAuditor Exporter tool to download the inspection along with its new archived status.

`True` indicates the inspection is archived and `False` indicates the inspection is not archived.

SQL data type: `Boolean`
