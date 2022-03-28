Although Area and Region aren't available directly from our connectors at the moment, we do have a dedicated Sites API that we can query directly from within Power BI. To add a table of Areas and Regions, do the following:

* Open Query Editor (Click `Transform Data`)
* Click `Manage Parameters` then `New Parameter`
* Name the Parameter `API Token` (the capitalization matters, ensure it's named exactly like this) and in `Current Value` enter your iAuditor API token. If you don't have the one you originally used, you can safely generate another from your account. 
* Click `New Source` then `Blank Query`
* Click `Advanced Editor`
* Copy the below code and paste it into the editor - be sure to replace any existing code in the box. 

```
let
    Source = Json.Document(Web.Contents("https://api.safetyculture.io/directory/v1/folders?with_ancestors=true", [Headers=[Authorization="Bearer " & #"API Token"]])),
    #"Converted to Table" = Table.FromRecords({Source}),
    #"Expanded folders" = Table.ExpandListColumn(#"Converted to Table", "folders"),
    #"Expanded folders_with_ancestors" = Table.ExpandListColumn(#"Expanded folders", "folders_with_ancestors"),
    #"Expanded folders_with_ancestors1" = Table.ExpandRecordColumn(#"Expanded folders_with_ancestors", "folders_with_ancestors", {"folder", "ancestors", "members_count"}, {"folder", "ancestors", "members_count"}),
    #"Removed Columns" = Table.RemoveColumns(#"Expanded folders_with_ancestors1",{"folders", "next_page_token", "members_count"}),
    #"Expanded folder" = Table.ExpandRecordColumn(#"Removed Columns", "folder", {"id", "name", "meta_label"}, {"id", "name", "meta_label"}),
    #"Renamed Columns" = Table.RenameColumns(#"Expanded folder",{{"id", "parent_id"}, {"name", "parent_name"}, {"meta_label", "parent_meta_label"}}),
    #"Expanded ancestors" = Table.ExpandListColumn(#"Renamed Columns", "ancestors"),
    #"Expanded ancestors1" = Table.ExpandRecordColumn(#"Expanded ancestors", "ancestors", {"id", "name", "meta_label"}, {"id", "name", "meta_label"}),
    #"Removed Columns1" = Table.RemoveColumns(#"Expanded ancestors1",{"parent_name", "parent_meta_label", "id"}),
    #"Renamed Columns1" = Table.RenameColumns(#"Removed Columns1",{{"parent_id", "parent_site_id"}, {"meta_label", "type"}}),
    #"Filtered Rows" = Table.SelectRows(#"Renamed Columns1", each ([name] <> null)),
    #"Added Custom" = Table.AddColumn(#"Filtered Rows", "Custom", each "location_" & Text.Remove([parent_site_id],"-")),
    #"Renamed Columns2" = Table.RenameColumns(#"Added Custom",{{"Custom", "parent_location_id"}}),
    #"Removed Columns2" = Table.RemoveColumns(#"Renamed Columns2",{"parent_site_id"}),
    #"Reordered Columns" = Table.ReorderColumns(#"Removed Columns2",{"parent_location_id", "name", "type"})
in
    #"Reordered Columns"
```

* Click `Done` and the table should populate with your areas and regions.
* Take this opportunity to rename the table to `area_region`. The field to change is in the top right corner of your screen. 

* Click `Close & Apply` and allow the report to refresh
* Open the relationship view (third icon down on the far left)
* Create a relationship between `parent_location_id` of your new table with `site_id` of the `sites` table. 

## Optional: Adding Area, Region, State and Country to the Sites table
* Return to report view and select the `sites` table
* Add 4 measures in your `sites` table and enter these DAX expressions (one expression per measure) for each one: 

`m. Area = CALCULATE(SELECTEDVALUE(area_region[name]), FILTER(area_region, area_region[type] = "area"))`

`m. Region = CALCULATE(SELECTEDVALUE(area_region[name]), FILTER(area_region, area_region[type] = "region"))`

`m. Country = CALCULATE(SELECTEDVALUE(area_region[name]), FILTER(area_region, area_region[type] = "country"))`

`m. State = CALCULATE(SELECTEDVALUE(area_region[name]), FILTER(area_region, area_region[type] = "state"))`


* Add 4 new columns and enter these expressions (one expression per column, feel free to rename the columns to whatever you'd like): 

`Area = [m. Area]`

`Region = [m. Region]`

`State = [m. State]`

`Country = [m. Country]`



You should now have a fully populated Site, Area, and Region table. 