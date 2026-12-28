# Mornye SideStore Source

This repository automatically mirrors the Mornye iOS app as a SideStore/AltStore source. During mirroring, `LinkNowPlaying.appex` and the other contents of the app's `Extensions/` folder are moved into `PlugIns/` so SideStore can sign and install the widget. This is intended to improve compatibility with free Apple ID sideloading and help address `IXErrorDomain Code=8: Mismatched bundle IDs`.

## Add this source to SideStore

Copy this source URL:

```text
https://raw.githubusercontent.com/mokaillustra/mornye-sidestore/main/apps.json
```

In SideStore, open **Sources**, tap **+** or **Add Source**, paste the URL, and confirm to add the feed.

## Automatic updates

GitHub Actions checks the official [mornyeapp/Mornye](https://github.com/mornyeapp/Mornye) repository every six hours for its latest release. When a new IPA is available, the workflow moves the contents of the app's `Extensions/` directory into `PlugIns/`, removes the now-empty `Extensions/` directory, publishes the updated IPA as a release asset here, and updates `apps.json` with the new version and download details. A manual run replaces the existing release for that version. The workflow can also be run from the Actions tab.

## Credits and disclaimer

All rights to the Mornye application belong to its original developers, [mornyeapp/Mornye](https://github.com/mornyeapp/Mornye). This repository only provides a compatibility feed for SideStore users; it is an independent mirror and is not an official Mornye project.
