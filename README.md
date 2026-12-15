# WizeStream Uncensored Plugins

An optional community plugin catalog for
[WizeStream](https://github.com/wizdom13/WizeStream), including **NSFW plugins for
adult video services** such as PornHub and XVideos. This catalog is intended for
adults. It is published as [`index.json`](index.json); plugin packages and source
code are hosted by their authors.

## Purpose and scope

This repository provides a separate catalog for a broader range of streaming
services. **Some plugins listed here, including adult-service plugins, will not
be included in [WizeStream-Plugins](https://github.com/wizdom13/WizeStream-Plugins).**
The catalogs can also share entries, such as Twitch and Dailymotion; each maintains
its own list of signed package versions.

Users choose whether to add this catalog and which plugins to install. The
plugins are optional and are not bundled with the WizeStream application. Adding
the catalog makes its entries available for review; it does not install them.
Adult-service entries are marked with `nsfw: true` so users can choose whether
to show them in WizeStream's **Available** list.

> Plugins execute inside WizeStream with the app's permissions. Catalog inclusion
> is not a security audit. Install packages only from publishers you trust.

## Install a plugin

Use a WizeStream build that includes **Settings → Plugins**. External plugins
require **Android 7 / API 24 or newer**; individual packages may require a newer
Android or host version. The app's built-in services remain available on Android 6.

1. Open **Settings → Plugins** and enable **Allow plugins** after reading the
   explanation.
2. Choose **Add repository** and enter this catalog's raw JSON URL:

   ```text
   https://raw.githubusercontent.com/wizdom13/WizeStream-Uncensored-Plugins/main/index.json
   ```

3. Use **Refresh repositories** if needed to load the catalog.
4. Enable **Show NSFW plugins** to display PornHub and XVideos. This setting is
   off by default. Select a compatible plugin under **Available** and confirm
   its installation.
5. Restart WizeStream when prompted to load the new service.

This catalog must be added explicitly, even if **WizeStream Plugins** is already
listed. Use the raw JSON URL above when adding a repository.
**Show NSFW plugins** controls the available catalog list; turning it off does
not disable an already installed plugin. Manage installed services under
**Installed**.

To play age-restricted videos, enable **Settings → Content → Show age restricted
content**. This is a separate playback setting from **Show NSFW plugins**.

Installed plugins can be updated, configured or uninstalled from **Installed**.
Package changes take effect after restarting the app. WizeStream verifies each
package's hash and signature and pins its publisher key on first installation;
updates must retain that key and increase `versionCode`.

This is a catalog of specific published versions. A new release in a plugin's
source repository does not automatically update this `index.json`: its entry must
be updated with the new signed package metadata. Once that change is published,
refresh the repositories in WizeStream to find the new version and confirm the
update under **Installed**.

Services already bundled with WizeStream do not need plugins. External packages
cannot replace a built-in provider. For compatibility and profile behavior, see
the [WizeStream plugin guide](https://github.com/wizdom13/WizeStream/blob/pipe/docs/plugins.md).

## Available services

| Plugin | Description | NSFW | Author | Source |
| --- | --- | --- | --- | --- |
| Twitch | Access Twitch through an external service plugin. | No | Jonas Mohr | [TwitchPipePipePlugin](https://github.com/MohrJonas/TwitchPipePipePlugin) |
| Dailymotion | Public videos, live streams, search, channels and playlists through native WizeStream API 2.0. | No | WizeStream contributors | [Dailymotion-WizeStream-Plugin](https://github.com/wizdom13/Dailymotion-WizeStream-Plugin) |
| Internet Archive | Search and play public audio and video items with individual track selection through native WizeStream API 2.0. | No | WizeStream contributors | [InternetArchive-WizeStream-Plugin](https://github.com/wizdom13/InternetArchive-WizeStream-Plugin) |
| PornHub | Public adult videos, search, channel navigation and supported downloads through native WizeStream API 2.0. | Yes | WizeStream | [PornHub-WizeStream-Plugin](https://github.com/wizdom13/PornHub-WizeStream-Plugin) |
| XVideos | Public adult videos, search, channel navigation, related items and supported downloads through native WizeStream API 2.0. | Yes | WizeStream | [XVideos-WizeStream-Plugin](https://github.com/wizdom13/XVideos-WizeStream-Plugin) |

[`index.json`](index.json) is the authoritative list of package versions, download
URLs and signatures. The app checks package compatibility before installation.

The native plugins require **Android 7 / API 24 or newer** and a WizeStream host
with version code at least `1063000` (1.63.0) and the entry's required capabilities.
Internet Archive 1.3.0 and PornHub 1.2.0 require `tag-catalog`; the signed Internet
Archive 1.2.0 and PornHub 1.1.0 entries remain available for compatible hosts without
that capability. WizeStream selects the highest compatible version for the same
plugin identity and publisher key.

## Contribute or update a plugin

1. Implement, build and sign the plugin. For a native WizeStream plugin, start with
   the [WizeStream Plugin Template](https://github.com/wizdom13/WizeStream-Plugin-Template).
2. Test the packaged plugin with a compatible WizeStream build, including its
   minimum supported Android version.
3. Publish the signed `.ppp` file at a stable HTTPS URL, such as a versioned GitHub
   release asset. Keep its source code publicly available; closed-source plugins
   are not accepted.
4. Open a pull request updating `index.json` and, for a new service, the table above.
   Include the source repository, release notes and the host/Android versions tested.

Copy package identity, versions, compatibility requirements, hash, signature and
public key from the publisher's generated catalog. Metadata must match the signed
package's `plugin.json`. Use an absolute HTTPS package URL when copying an entry
from another catalog; a relative URL would resolve against this repository.
Preserve `nsfw: true` for adult-service plugins when adding or updating entries.

### Supported contracts

| Contract | `host` | `apiVersion` | Starting point |
| --- | --- | --- | --- |
| Native WizeStream | `"wizestream"` | `"2.0"` | [WizeStream Plugin Template](https://github.com/wizdom13/WizeStream-Plugin-Template) |
| PipePipe-compatible | `"pipepipe"`, or omitted | `"1.0"` or `"1.1"` | A package built for the supported PipePipe contract |

Native entries also carry `minHostVersionCode`, `minAndroidSdk` and any
`requiredCapabilities` from the signed manifest. API compatibility alone does not
guarantee that every external package works on every supported device. Keep the
publisher's declared requirements intact and test the actual package.

### Catalog structure

The root object uses `formatVersion: 1`, a catalog `name`, and a `plugins` array.
This example describes a PipePipe-compatible entry; its cryptographic values are
placeholders and must be replaced with those generated for the published package.

```json
{
  "formatVersion": 1,
  "name": "WizeStream Uncensored Plugins",
  "plugins": [
    {
      "pluginId": "org.example.myservice",
      "name": "MyService",
      "versionCode": 3,
      "versionName": "1.2.0",
      "host": "pipepipe",
      "apiVersion": "1.0",
      "author": "Jane Doe",
      "package": "https://example.com/myservice-3.ppp",
      "sha256": "<64 hexadecimal characters>",
      "signature": "<Base64 Ed25519 signature over the raw SHA-256 digest>",
      "publicKey": "<Base64 raw 32-byte Ed25519 public key>",
      "description": "Short description",
      "nsfw": false
    }
  ]
}
```

`description` and `nsfw` are optional in the format; adult-service entries in this
catalog must set `nsfw: true`. `sha256` covers the exact published archive;
the signature is over the raw **32 digest bytes**, not their hexadecimal text.
The public key in the catalog is the raw key, not a PEM or X.509 document. The
native template generates these values in the host's required format.

### Contribution rules

- Keep `pluginId` stable and increase `versionCode` for each update.
- Retain the publisher's signing key; a different key is rejected for an already
  trusted plugin identity, including after uninstalling it.
- The plugin must perform its advertised function and disclose any data collection.
- No malware, ad injection or tracking.
- Entries may be removed if a plugin is abandoned, broken or harmful.

Report service-specific problems to the plugin author. Report a broken catalog
entry through this repository's [issues](https://github.com/wizdom13/WizeStream-Uncensored-Plugins/issues).

## License

See [LICENSE](LICENSE) for the GNU GPLv3 license included with this repository.
Each plugin retains its own license and attribution.
