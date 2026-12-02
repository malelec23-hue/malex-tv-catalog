# Malex TV Catalog

Public JSON feed consumed by Malex Launcher from `catalog.json` on the `main` branch.

## Add or update an app

1. Open `catalog.json` and edit the `apps` list.
2. Add one object per app using the fields below.
3. Set `updatedAt` to the current UTC time in ISO 8601 format.
4. Commit the change to `main`. Malex fetches the latest feed when the Catalog section opens; use **Actualizar** to retry manually.

Only list apps and download sources that you are authorized to distribute or promote. `sourceUrl` must be an HTTPS source URL. Do not upload APK files, passwords, tokens, or other credentials here.

```json
{
  "id": "unique-app-id",
  "name": "Application name",
  "category": "Category",
  "description": "Short description",
  "downloadCode": "DOWNLOAD_CODE",
  "sourceUrl": "https://official-source.example/app"
}
```

Malex can copy `downloadCode` and open Saltamontes Downloader, but Saltamontes does not expose a confirmed public mechanism for Malex to prefill the code automatically.