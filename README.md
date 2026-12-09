# Dropbox Download Manager — Bulk Dropbox Downloader

Bulk download files from Dropbox with a desktop app for Windows, macOS, and Linux. Browse your Dropbox account, select multiple files or entire folders, and download them through a local transfer queue with parallel downloads, automatic retries, and progress tracking.

![Dropbox Download Manager showing the file browser and download progress](.github/assets/screen.png)

## Features

- Download multiple Dropbox files and folders in one queue.
- Browse folders and calculate their total download size.
- Download large files using parallel ranged requests.
- Automatically retry recoverable download failures.
- Skip previously downloaded files when their size matches Dropbox metadata.
- Track download speed, progress, and estimated time remaining.
- Prevent system sleep while downloads are running.

## How to bulk download files from Dropbox

1. Complete the [setup](#setup) below and start the app.
2. Select **Authenticate with Dropbox** and complete authorization.
3. Select the files and folders you want to download.
4. Under **Save to**, select **Choose folder** to pick a local destination.
5. Select **Download** to start the transfer queue.

The app requires a Dropbox API app key and authorization to access your account.

## Setup

1. Create a Dropbox API app in the [Dropbox App Console](https://www.dropbox.com/developers/apps), then grant it the `files.metadata.read` and `files.content.read` scopes. For full-account browsing, choose **Full Dropbox** access; choose **App folder** if that restricted scope is sufficient.
2. Set `dropbox.appKey` in `app.config.json` to your app key. The file is pre-created from `app.config.example.json` and ignored by Git.
3. Install and start the application:

   ```bash
   npm install
   npm run dev
   ```

Select **Authenticate with Dropbox**. The app opens the browser, and Dropbox shows an authorization code after approval; paste that code into the app. This matches the CLI-style OAuth flow, with PKCE and an offline refresh token. The app key is public; do not enter an app secret.

`app.config.json` contains all app-specific OAuth and transfer properties. In a packaged app, place this file in the application's user-data directory, or set `DB_DWNL_CONFIG` to its absolute path before launching.

## Download behaviour

- The Dropbox tree is loaded on demand.
- Open a folder's three-dot menu and choose **Show folder size** to total all files in that folder and its subfolders. The size appears beside the folder name; choose the action again to recalculate it.
- Choose **Refresh** in that menu to reload the folder's immediate contents from Dropbox. Existing selections and expanded branches are kept for unchanged entries; removed entries are cleared from the selection.
- File and folder selections are expanded into a transfer queue.
- Automatic system sleep is prevented while the download queue is being prepared or processed; the screen can still turn off. Normal sleep behavior resumes when the queue completes or fails.
- Transfer progress continues updating while the window is inactive. Byte updates are batched separately from a scrollable history of the latest 200 activity messages, so completed-file messages remain visible while another file downloads.
- While downloading, the progress panel shows download speed and estimated time remaining for the queue, based on a rolling average of recent transfers. Skipped files do not inflate the speed; the estimate recalculates as the connection speed changes.
- The official Dropbox SDK streams downloads to `.part` files, uses ranged parallel requests for large files (including 10 GB files), retries recoverable failures within a run, and validates completed content before the file is committed. A new run removes any leftover `.part` file and restarts that incomplete file cleanly.
- Before each download, the app checks the destination volume for enough free space for a fresh copy.
- Existing successful files are skipped when their size matches Dropbox metadata.

Credentials are stored using Electron's operating-system-backed `safeStorage` facility where the platform provides it.

## Frequently asked questions

### Can I download an entire Dropbox folder?

Yes. Select a folder to queue its files and subfolders for download. You can also select multiple files or folders in one run.

### Can I download large files?

Yes. Large files use parallel ranged requests, and recoverable transfer failures are retried automatically within a run. The app checks available disk space before each file download.

### Can I resume interrupted downloads?

On a new run, completed files are skipped when their size matches Dropbox metadata. Incomplete files restart from the beginning; leftover `.part` files are removed before downloading a fresh copy.

### What Dropbox access does the app need?

Create a Dropbox API app with the `files.metadata.read` and `files.content.read` scopes. Choose **Full Dropbox** to browse your account, or **App folder** to restrict access to that app's folder. Follow the [setup instructions](#setup) to authorize access.

## Configuration (`app.config.json`)

This project was created as a desktop alternative to `dbxcli` for browsing and downloading Dropbox files. Register your own Dropbox API app as described in [Setup](#setup), then configure its app key and transfer settings in `app.config.json`:

```json
{
  "dropbox": {
    "appKey": "YOUR_DROPBOX_APP_KEY",
    "authorizationUrl": "https://www.dropbox.com/oauth2/authorize",
    "tokenUrl": "https://api.dropboxapi.com/oauth2/token",
    "tokenAccessType": "offline",
    "scopes": []
  },
  "downloads": {
    "parallelDownloads": 4,
    "maxAttempts": 3,
    "retryDelayMs": 500
  }
}
```

The App main goal was to fix buggy behavior of `dbxcli` and it's mostly repeat its functionality of browsing and downloading the dropbox files. Taking that just for the testing purposes before registering your own dropbox oauth app, you can try to use original `dbxcli` app id:
```json
{
  "dropbox": {
    "appKey": "<< Value from https://github.com/dropbox/dbxcli/blob/e3b771cb79e693452174201ea19d5d7062d18174/cmd/root.go#L37 >>",
    "authorizationUrl": "https://www.dropbox.com/oauth2/authorize",
    "tokenUrl": "https://api.dropboxapi.com/oauth2/token",
    "tokenAccessType": "offline",
    "scopes": []
  },
  "downloads": {
    "parallelDownloads": 4,
    "maxAttempts": 3,
    "retryDelayMs": 500
  }
}
```

## Packaging

The project uses electron-builder for installers. Build for the current platform with:

```bash
npm run dist
```

Or build a specific target:

```bash
npm run dist:mac
npm run dist:win
npm run dist:linux
```

Artifacts are written to `release/`: DMG and ZIP on macOS, an NSIS setup executable on Windows, and AppImage/DEB packages on Linux. Build each platform on that platform when possible, especially for signed releases.

After installing, copy `app.config.example.json` to the user-data config path reported by the app and set `dropbox.appKey`. Do not package access tokens or `settings.bin`; they are created per user after authentication.
