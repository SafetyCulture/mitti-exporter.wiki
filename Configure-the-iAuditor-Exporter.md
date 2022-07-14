1. Open your command-line application. This can be “PowerShell” for Windows and “Terminal” for macOS.
2. In your command line window, navigate to the location where you stored the iAuditor Exporter. Learn how to change directory or folder using command lines on [Windows](https://docs.microsoft.com/windows-server/administration/windows-commands/cd) and [macOS](https://github.com/0nn0/terminal-mac-cheatsheet#core-commands).
3. Run the following command line:
  `./iauditor-exporter configure`
    <details>
      <summary>macOS users</summary>

    If you’re running macOS, you may come across the following error message: “iauditor-exporter” cannot be opened because the developer cannot be verified. You can go to your Mac’s System Preferences > Security & Privacy > General settings to **Allow Anyway**, then retry the command line and click **Open** in the pop-up window.

    ![allow-iauditor-exporter](https://cdn.kustomerhostedcontent.com/media/5f43d9f2d8e9a40019dc913b/50d98610748bf23c5822cfb7b8b303f9.png)

    </details>
    <details>
      <summary>Windows Command Prompt users</summary>

    If you're using Windows Command Prompt rather than PowerShell, the command above may return an error. If you get an error around "." not being recognized, run `.\iauditor-exporter configure` or `iauditor-exporter configure`.

    </details>

4. Proceed accordingly to open the configuration file:
    <details>
      <summary>Windows PowerShell</summary>

      Run the following command line: `notepad.exe iauditor-exporter.yaml`

    </details>
    <details>
      <summary>All other command-line applications</summary>

      Run the following command line: `open iauditor-exporter.yaml`

    </details>
   If you have any trouble opening the configuration file, return to the folder where you stored the iAuditor Exporter and double-click "iauditor-exporter.yaml" to open it.

5. For a basic configuration, update the following fields:
   * **access_token**: Input your [iAuditor API token](https://help.safetyculture.com/en_us/1063650457-rkCBKDK4P).
   * **modified_after**: Specify the date and time to start inspection exports from, based on the date inspections are modified, in Coordinated Universal Time (UTC). This field supports [multiple date and time formats](#exportmodified_after).
6. Save the changes to the configuration file. You can check out [all configuration options](#) on this page.
7. Proceed to [run the iAuditor Exporter](https://github.com/SafetyCulture/iauditor-exporter/wiki/Export-data).

***

## Configuration options

The iAuditor Exporter relies on configuration files to determine what and where to export data and from which account's perspective.

When you download and configure the iAuditor Exporter for the first time, you will come across the following configuration options in the default "iauditor-exporter.yaml" file:

```yaml
access_token: ""
api:
  proxy_url: ""
  tls_cert: ""
  tls_skip_verify: false
  url: https://api.safetyculture.io
csv:
  max_rows_per_file: 1000000
db:
  connection_string: ""
  dialect: mysql
export:
  incremental: true
  inspection:
    archived: "false"
    completed: "true"
    included_inactive_items: false
    limit: 100
    skip_ids: []
    web_report_link: private
  media: false
  media_path: ./export/media/
  modified_after: ""
  path: ./export/
  site:
    include_deleted: false
    include_full_hierarchy: false
  tables: []
  template_ids: []
report:
  filename_convention: INSPECTION_TITLE
  format:
  - PDF
  preference_id: ""
```

The following table outlines each configuration field's purpose and accepted values:

> Make sure you leave a space (` `) between each configuration field and its value. For example, take note of the space between `:` and `"` for `access_token: "de8g4e68bg...3acb983b5211"`.

|   Configuration   |   Description   |   Example   |   Default   |
|-------------------|-----------------|-------------|-------------|
|access_token (**mandatory**)|Your [iAuditor API token](https://help.safetyculture.com/en_us/1063650457-rkCBKDK4P).|`de8g4e68bg...3acb983b5211`|`""`|
|api.proxy_url|The proxy URL to go through for API requests.|`"http://my-proxy.corp.com"`|`""`|
|api.tls_cert|The custom root CA certificate to use for API requests.|`"/path/to/my/root-ca.pem"`|`""`|
|api.tls_skip_verify|The flag to skip or not skip API TLS certificate verifications.|`true` or `false`|`false`|
|api.url|The iAuditor API URL. The default value should be used at all times.|`https://api.safetyculture.io`|`https://api.safetyculture.io`|
|db.connection_string|The database connection string.|SQL: `sqlserver://user:pass@localhost:1433?database=dbname` <br /> MySQL: `user:pass@tcp(127.0.0.1:3306)/dbname?charset=utf8mb4&parseTime=True&loc=Local` <br /> Postgres: `postgresql://user:pass@localhost:5434/dbname`|`""`|
|db.dialect|The database dialect.|`mysql` or `postgres` or `sqlserver`|`mysql`|
|export.incremental|The flag to remember or not remember where the last export run for actions, action_assignees, inspections, inspection_items, and templates tables have gotten up to. We recommend keeping this set to `true`, so that the iAuditor Exporter only exports new or updated data.<br><br> Please note that if this is set to false, all previously exported data will be truncated.|`true` or `false`|`true`|
|export.inspection.archived|The flag to export archived or active or both archived and active inspections.|`"true"` or `"false"` or `"both"`|`"false"`|
|export.inspection.completed|The flag to export completed or incomplete or both completed and incomplete inspections.|`"true"` or `"false"` or `"both"`|`"true"`|
|export.inspection.included_<br>inactive_items|The flag to include or not include inactive question items in the inspection_items table for CSV and SQL. This is relevant to templates that use [Logic fields (smartfield)](https://help.safetyculture.com/en_us/1063912808-Hyoj7dFEP), where items nested under a Logic field that hasn't been triggered are considered inactive.<br><br>Please note that this setting can only be set before the database table is created. If you need to change this at a later date, drop the table first and allow it to be recreated.|`true` or `false`|`false`|
|export.inspection.limit|The limit for the number of inspections that gets processed per batch. This only applies to CSV and SQL exports.|`50`|`100`|
|export.inspection.skip_ids|The inspection IDs to skip for inspection exports.|`["audit_a3a4dcfa...8bdd55e7","audit_`<br>`117df5ec...6332c485"]`|`[]`|
|export.inspection.web_report_link|The flag to export private (requires log in to iAuditor) or [public](https://help.safetyculture.com/en_us/000687-BkzsulyUv) inspection report links.|`private` or `public`|`private`|
|export.media|The flag to export media with CSV and SQL exports or not.|`true` or `false`|`false`|
|export.media_path|The absolute or relative path to save exported media files.|`C:\Documents\Inspection-media\`|`./export/media/`|
|export.modified_after|The timestamp in Coordinated Universal Time (UTC) to start inspections and actions exports. This field accepts multiple date formats. If you want to export all time data from your organization, leave the default setting.|`2006-01-02T15:04:05.000Z`<br>`Mon, 02 Jan 2006 15:04:05 MST`<br>`02 Jan 06 15:04 MST`<br>`Monday, 02-Jan-06 15:04:05 MST`<br>`Mon Jan 2 15:04:05 2006`<br>`Mon Jan 2 15:04:05 MST 2006`<br>`2006-01-02`<br>`02 Jan 2006`|`""`|
|export.path|The absolute or relative path to save exported data. This applies to all formats except for SQL.|`C:\Documents\iAuditor\`|`./export/`|
|export.site.include_deleted|The flag to include or not include deleted sites in sites table exports.|`true` or `false`|`false`|
|export.site.include_full_hierarchy|The flag to include full sites hierarchy in table e.g. areas, regions, etc.|`true` or `false`|`false`|
|export.tables|The CSV and/or SQL tables to export. By default, the iAuditor Exporter exports [all data set tables](https://github.com/SafetyCulture/iauditor-exporter/wiki/Export-data), unless specified.|`[inspections,inspection_items]`|`[]`|
|export.template_ids|The template IDs to filter by for inspections and schedules export.|`["template_0dda96ce...802197ea","templ`<br>`ate_89e72faa...bd30f88c"]`|`[]`|
|report.filename_convention|The naming convention for inspection report exports. Either by the [inspection title](https://help.safetyculture.com/en_us/1286768606-Sk1GuF4D) or the inspection ID.|`INSPECTION_TITLE` or `INSPECTION_ID`|`INSPECTION_TITLE`|
|report.format|The format for inspection report exports.|`["PDF"]` or `["WORD"]` or `["PDF","WORD"]`|`["PDF"]`|
|report.preference_id|The [report layout](https://help.safetyculture.com/en_us/1064174422-BkeAqPF4D) to apply for PDF and Word inspection reports. Please note that only report layouts for all templates can be used. Learn how to [retrieve layout IDs](https://developer.safetyculture.io/#search-report-layouts).|`"22af6c2b-e279-40b1-874f-0a4340930b6f"`|`""`|
