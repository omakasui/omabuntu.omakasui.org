# APT Repositories

Omabuntu maintains two APT repositories for packages Ubuntu doesn't carry, or carries in an older version.

| Repository              | Contains                                                                      |
| ----------------------- | ----------------------------------------------------------------------------- |
| `core.omakasui.org`     | Packages installed on every system, such as `omakub-walker` and `omakub-nvim` |
| `packages.omakasui.org` | Optional packages, and newer builds where Ubuntu's version lags               |

Both are configured during installation by two keyring packages, `omakasui-archive-keyring` and `omakasui-core-archive-keyring`, which install the signing keys and the sources. Every update runs `omakub update keyring`, which reinstalls them if one is missing; `omakub update keyring --force` reinstalls them anyway. The keys live in `/usr/share/keyrings/`, the sources in `/etc/apt/sources.list.d/omakasui.sources` and `omakasui-core.sources`.

## Release Channels

Both repositories have a **stable** and a **dev** suite for each release, such as `noble` and `noble-dev`. Switching via _Update > Channel_ in the Omabuntu Menu updates both sources: the stable channel uses the stable suites, the rc and dev channels the dev suites. See [Channels](/manual/configuration/updates#channels).

```bash
omakub version channel   # stable, dev, or both suites when they differ
```
