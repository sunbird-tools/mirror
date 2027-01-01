# Sunbird mirror

A copy of the files at https://assets.sunbird.tools and https://plugins.sunbird.tools, served at https://sunbird-tools.github.io/mirror/ for networks whose DNS, router or antivirus blocks `sunbird.tools`. [Sunbird](https://github.com/sunbird-tools/sunbird) uses it by itself when those sites can't be reached.

| Path | Same as |
|---|---|
| `/` | `assets.sunbird.tools/` (without `site.tar.gz`) |
| `/prerelease/` | `assets.sunbird.tools/prerelease/` |
| `/registry/` | `plugins.sunbird.tools/` |

Nothing is edited here. [`deploy.yml`](.github/workflows/deploy.yml) lays the files out from [Sunbird's releases](https://github.com/sunbird-tools/sunbird/releases) and the [plugins](https://github.com/sunbird-tools/plugins) registry after each Sunbird build, and every six hours.

Never give this repository's Pages a custom domain: GitHub would then redirect the github.io address to it, and the mirror would be blocked along with it.

Please report problems in [sunbird-tools/sunbird](https://github.com/sunbird-tools/sunbird/issues).
