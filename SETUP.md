# Setup — VidPickX 3.0.0

[한국어](SETUP_KO.md) · [README](README.md)

## Browser-only

Chrome 116 or later is the manifest minimum. Product acceptance was performed in Chrome 159 on Windows; other Chromium browsers may differ.

1. Download `VidPickX-3.0.0-Browser.zip` from [GitHub Releases](https://github.com/HSKIMRobert/VidPickX-Public/releases) and verify its published SHA-256.
2. Extract it to a permanent folder. Open `chrome://extensions`, enable Developer mode, select Load unpacked and choose the extension subfolder containing `manifest.json`.
3. Pin VidPickX. Open a media page you are authorized to save, open VidPickX from that tab, choose a save folder or browser Downloads and select the desired media and available quality.
4. Choose Auto, English or Korean. Grant only the site permissions required for the selected media. All-site access is optional.
5. Check the output file. If delivery is uncertain, inspect the destination before trying again; avoid overwriting original files.

No Windows Native Host or runtime is needed for Browser-only.

If a Chromium browser does not support the File System Access directory picker (for example, some Brave configurations), use the browser Downloads option. Direct folder selection depends on browser support.

## Full Edition (Windows x64)

Full Edition will be released separately with its own verified runtime and installation/removal instructions. It is not available for public installation yet. Do not use development commands, manually edit allowed origins, disable integrity checks or substitute arbitrary executables.

## Troubleshooting and removal

Use the browser's normal extension management to troubleshoot or remove VidPickX. User-saved outputs are separate from extension settings; preserve desired files before removing the extension.

See [Privacy](PRIVACY.md) and [Security](SECURITY.md).
