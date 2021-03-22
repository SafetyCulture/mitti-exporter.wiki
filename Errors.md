This page outlines the errors you may come across when running the iAuditor Exporter.

### 401 Unauthorized

The `401 Unauthorized` error indicates a problem with the **access_token** in your [configuration file](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter). Either the token is missing, or the existing token is invalid or has expired.

### 403 Forbidden

The `403 Forbidden` error indicates a problem with your token's permissions. Keep in mind an API token follows the permissions assigned to the iAuditor account that generated the token. [Some data sets](https://github.com/SafetyCulture/iauditor-exporter/wiki/Export-data) require certain permissions, so make sure you [have those permissions assigned](https://help.safetyculture.com/en_us/1064273113-Hyv7g_tVv) before exporting.

### 504 Gateway Timeout

The `504 Gateway Timeout` error indicates a problem with the amount of data that's been processed. You can lower the `export.limit` [configuration](https://github.com/SafetyCulture/iauditor-exporter/wiki/Configure-the-iAuditor-Exporter#configuration-options) to reduce the amount of data that gets processed per batch. Then delete the "export" folder in the iAuditor Exporter directory and export again.

### All other errors

If you encounter any errors that aren't `401 Unauthorized` or `403 Forbidden`, please [contact our customer support team](https://safetyculture.com/contact-us/) and provide your iAuditor Exporter logs. You can find the logs in the same folder/directory as your iAuditor Exporter, named `logs.log`.
