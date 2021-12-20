The iAuditor Exporter can export the following inspection-related data sets:
* [Inspections](#Inspections): Lists the inspections you have access to.
* [Inspection items](#Inspection-items): Exports the inspection data you have access to.

***

## Inspections

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|audit_id|The unique identifier of an inspection.|`audit_a5450a00...8c301490`|`string`|
|name|The [name or title](https://help.safetyculture.com/en_us/1064470069-Sk8Bf_YVD) of an inspection.|`3 Mar 2021 / Jack Han`|`string`|
|archived|The indicator for whether an inspection is archived or not.|`TRUE` or `FALSE`|`boolean`|
|owner_name|The username of an inspection's owner.|`Jack Han`|`string`|
|owner_id|The unique identifier of an inspection owner's account.|`user_4dc2e6b1...f0898faa`|`string`|
|author_name|The username of an inspection' author.|`John Smith`|`string`|
|author_id|The unique identifier of an inspection author's account.|`user_f9a117f8...6a733b3a`|`string`|
|score|The score achieved for an inspection.|`90`|`float`|
|max_score|The maximum achievable score for an inspection|`100`|`float`|
|score_percentage|The score percentage achieved for an inspection. The percentage is represented in full, so 100% is shown as `100`. Depending on the tool you use, you may want to divide this column by 100 to render the data as percentages.|`90`|`float`|
|duration|The time taken to conduct an inspection, represented in seconds. Please note that [inspection duration is only recorded on the iAuditor mobile app](https://help.safetyculture.com/1478688895-SJDXSvtVw).|`240`|`string`|
|template_id|The unique identifier of an inspection's template.|`role_71614857...02eb3130`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|template_name|The name or title of an inspection's template.|`Health & Safety Inspection Report`|`string`|
|template_author|The username of an inspection's template author.|`Jack Han`|`string`|
|site_id|The unique identifier of an [inspection's site](https://support.safetyculture.com/team-management/add-sites-to-your-organization/). You can refer to your [sites data set table](https://github.com/SafetyCulture/iauditor-exporter/wiki/Organization-data-sets#sites) to find out each site's label.|`location_359a89f9...1ae20ff2`|`string`|
|date_started|The date and time an inspection was created in Coordinated Universal Time (UTC).<br><br>Please note that this may differ at times from the actual starting date and time for an inspection, such as when an inspection is created via our public API, then subsequently edited and completed by a user. For this reason, we recommend that you use the `conducted_on` column to track inspections' starting date and time.|`2021-03-03T10:48:25.064Z`|`datetime`|
|date_completed|The date and time an inspection was completed in Coordinated Universal Time (UTC).<br><br>Please note that a completed inspection can be completed again, which would update the date completed value.|`2021-03-03T12:58:23.011Z`|`datetime`|
|date_modified|The date and time an inspection was last modified in Coordinated Universal Time (UTC).<br><br>Please note that an inspection's date modified value updates whenever the inspection is edited.|`2021-03-03T12:58:23.011Z`|`datetime`|
|created_at|The date and time an inspection was first synced or created on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T10:48:25.064Z`|`datetime`|
|modified_at|The date and time an inspection was last synced or modified on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the inspections data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|document_no|The [document number](https://help.safetyculture.com/en_us/1064470069-Sk8Bf_YVD) of an inspection.|`Han_002681`|`string`|
|prepared_by|The username of an inspection's author.<br><br>Please note that this field assumes the template uses the ["Person" response type](https://help.safetyculture.com/en_us/1064470069-Sk8Bf_YVD), which auto-populates the response with an inspection's author. However, because this a type of question, a user can type in anything to replace the auto-populated name.|`John Smith`|`string`|
|location|The location address and coordinates of an inspection.|`2 Lacey St, Surry Hills NSW 2010,<br>Australia (-33.8858808, 151.2116917)`|`string`|
|conducted_on|The date and time an inspection was started in Coordinated Universal Time (UTC).<br><br>Please note that this field assumes the template uses the ["Inspection date" response type](https://help.safetyculture.com/en_us/1064470069-Sk8Bf_YVD), which auto-populates the response with an inspection starting date and time. However, because this is a type of question, a user can select any date and time to replace the auto-populated value.|`2021-03-03T10:48:25.064Z`|`datetime`|
|personnel|This is an old field from an older version of the iAuditor template editor. This column only populates if you've exported inspection data that was created prior to late-2019.|N/A|`string`|
|client_site|This is an old field from an older version of the iAuditor template editor. This column only populates if you've exported inspection data that was created prior to late-2019.|N/A|`string`|
|latitude|The latitude coordinates of an inspection's location.|`-33.8858808`|`string`|
|longitude|The longitude coordinates of an inspection's location.|`151.2116917`|`string`|
|web_report_link|The URL of an inspection report. Depending on your configuration, the links are either private (requires log in to iAuditor) or [public](https://help.safetyculture.com/en_us/1063814672-BkzsulyUv).|`https://app.safetyculture.io/report`<br>`/audit/audit_a5450a00...8c301490`<br>or<br>`https://app.safetyculture.io/report`<br>`/public/audit/8b5965a4...e820fe78`|`string`|

## Inspection items

|Column|Description|Example|SQL data type|
|-----|-----|-----|-----|
|id|The unique identifiers of an item and the inspection its part of, separated by an underscore (`_`). Keep in mind that an `item_id` is only unique to the template, so this column can be used to make each `item_id` unique to each inspection.|`audit_a5450a00...8c301490_07`<br>`9f6f6b-...-3ec5941a7491`|`string`|
|item_id|The unique identifier of an item.|`079f6f6b-...-3ec5941a7491`|`string`|
|audit_id|The unique identifier of an inspection.|`audit_a5450a00...8c301490`|`string`|
|item_index|This column helps sort inspections into the order they're conducted in with a numerical index. The number runs from `1` up until the last question of an inspection, then resets for the next inspection.<br><br>To use this column for sorting, first sort by `audit_id`, then by `item_index`.|`12`|`integer`|
|template_id|The unique identifier of an inspection's template.|`template_71614857...02eb3130`|`string`|
|parent_id|The unique identifier of an item's parent item. Please note that a page or `section` item's `parent_id` is the same as its `item_id`. |`079f6f6b-...-3ec5941a7491`|`string`|
|created_at|The date and time an inspection was first synced or created on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T10:48:25.064Z`|`datetime`|
|modified_at|The date and time an inspection was last synced or modified on the SafetyCulture server in Coordinated Universal Time (UTC).|`2021-03-03T12:58:23.011Z`|`datetime`|
|exported_at|The date and time the inspection items data set table was exported via the iAuditor Exporter in the local timezone.|`2021-03-04T13:06:29.599871+11:00`|`datetime`|
|type|The item type of an item. Please note that in some cases, the `type` value of an item may change if the item is modified. For example:<br><br>A `question` becomes `list` if the associated response set has more than five responses and/or has at least one response that contains 30 or more characters.|`question`<br>`list`<br>`media`<br>`signature`<br>`slider`<br>`text`<br>`textsingle`<br>`address`<br>`checkbox`<br>`datetime`<br>`drawing`<br>`category`<br>`section`<br>`smartfield`<br>`information`<br>`dynamicfield`<br>`element`<br>`primeelement`|`string`|
|category|The label of an item's parent section or page.|`Title Page`|`string`|
|category_id|The unique identifier of an item's immediate parent section or page. For example, if an item is not part of a section, then its `category_id` is the page's `item_id`.|`079f6f6b-...-3ec5941a7491`|`string`|
|organisation_id|The unique identifier of the iAuditor organization.|`role_e07b6ac0...182f65d9`|`string`|
|parent_ids|The unique identifiers of an item's parent items. Each cell is a comma separated list of all the `item_id`s a given item is nested under. For example, an item can be part of a section that's on an inspection page, meaning its `parent_ids` are the `item_id`s of both the page and the section, separated by commas.|`22afcd64-...-3fe37c0229f9,07`<br>`9f6f6b-...-3ec5941a7491`|`string`|
|label|The label of an item|`Has top management taken accountability`<br>`for the effectiveness of the QMS?`|`string`|
|response|The label of a multiple-choice question's response. Please note that this populates only when an item has a response.|`Yes`|`string`|
|response_id|The unique identifier of a multiple-choice question's response.|`060ace00-1f61-468e-9c42-918fa93badcf`|`string`|
|response_set_id|The unique identifier of a multiple-choice question's response set, including both [custom response sets](https://help.safetyculture.com/en_us/1255277532-H19tdtVw) and [Global Response Sets](https://help.safetyculture.com/en_us/1064273140-B1GTmOFNw).|`c6c011ed-4ade-460d-a04b-da730834b667`|`string`|
|is_failed_response|The indicator for whether a question has received a failed response or not. iAuditor allows responses to be [marked as failed](https://help.safetyculture.com/en_us/1064142118-SkE5mOtNv) so that they can be flagged for analytics purposes and more.|`TRUE` or `FALSE`|`boolean`|
|comment|The notes added to an item. iAuditor allows users to add notes to questions as comments.|`This is a note.`|`string`|
|media_files|The list of media attachments. |`209f5a51...d0033a4bdd37.png`|`string`|
|media_ids|The unique identifier of a media attachment.|`3a530ebf-...-bd1ac8103291`|`string`|
|media_hypertext_reference|The API endpoints of an item's media attachments. Each cell is a comma separated list of all media attachments connected to an item. You can make `GET` API requests to download media attachments.|`https://api.safetyculture.io/audits/audit`<br>`_a5450a00...8c301490/media/3d7cef18-...43`<br>`4655b5`|`string`|
|score|The score achieved for an inspection.|`90`|`float`|
|max_score|The maximum achievable score for an inspection|`100`|`float`|
|score_percentage|The score percentage achieved for an inspection. The percentage is represented in full, so 100% is shown as 100. Depending on the tool you use, you may want to divide this column by 100 to render the data as percentages.|`90`|`float`|
|mandatory|The indicator for whether an item is mandatory or not. iAuditor allows questions to be [marked as mandatory](https://help.safetyculture.com/en_us/1064109300-Hkcb4uFEw) so that an inspection can only be completed once all mandatory questions have been answered.|`TRUE` or `FALSE`|`boolean`|
|inactive|The indicator for whether an item is inactive or not. This could include questions that are nested under [Logic fields (smartfields)](https://help.safetyculture.com/1063912808-Hyoj7dFEP), where items nested under a Logic field that hasn't been triggered are considered inactive.|`TRUE` or `FALSE`|`boolean`|
|location_latitude|The latitude coordinates of a location question response.|`-33.8858808`|`string`|
|location_longitude|The longitude coordinates of a location question response.|`151.2116917`|`string`|
