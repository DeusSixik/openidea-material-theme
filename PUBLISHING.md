# Release and marketplace publication

The publisher ID for this repository is `deussixik`, matching the GitHub owner `DeusSixik`. Plugin IDs must begin with that prefix. The manifest uses `deussixik.material-theme`.

## Install the plugin tool

If `openidea-plugin` is not on `PATH`, install it with Rust and Cargo.

```powershell
cargo install --locked --git https://github.com/l0ng-ai/openidea ide-host --bin openidea-plugin
```

## Validate a release

Update `version` and `change-notes` in `plugin.toml`. Run from the repository root.

```powershell
openidea-plugin check .
```

For this data-only theme, validation and archive creation use `openidea-plugin check` and `openidea-plugin pack`.

## Create the publisher key

Generate a key once and keep the private key outside this repository. The command prints the public key for the registry entry.

```powershell
$publisherKey = Join-Path $env:APPDATA 'OpenIDEA\publisher-keys\deussixik.key'
New-Item -ItemType Directory -Force (Split-Path $publisherKey) | Out-Null
openidea-plugin keygen $publisherKey
```

Do not commit the private key. The repository `.gitignore` excludes common key file extensions.

## Sign and check the package

Use the version from `plugin.toml` in the output filename.

```powershell
New-Item -ItemType Directory -Force dist | Out-Null
$publisherKey = Join-Path $env:APPDATA 'OpenIDEA\publisher-keys\deussixik.key'
$package = 'dist/deussixik.material-theme-0.1.0.oiplugin'
openidea-plugin pack . --key $publisherKey --publisher deussixik --out $package
openidea-plugin check $package
$sha256 = (Get-FileHash $package -Algorithm SHA256).Hash.ToLowerInvariant()
$sha256
```

Create a GitHub release tagged `v0.1.0` in `DeusSixik/openidea-material-theme` and attach `H:\OpenIDEA_PLUGINS\deussixik.material-theme-0.1.0.oiplugin`. Its SHA-256 is `9aec56a6d9f2f09244aa019ebecfc355831bd8b678077adf6b12ac44da03b48f`.

## Submit to the community registry

Open a pull request in [l0ng-ai/openidea-plugins](https://github.com/l0ng-ai/openidea-plugins). For the first publication, add both files below. The registry records with this public key and the signed package digest are prepared in `H:\OpenIDEA_PLUGINS\registry-submission`. The package URL becomes live after you create the GitHub release and upload the archive.

`publishers/deussixik.toml`

```toml
name = "DeusSixik"
owners = ["DeusSixik"]
keys = ["aJZaSnDHf4GZDrDsx+9WFP7Ha9bQePS94Ny/oVH+0pY="]
revoked-keys = []
```

`plugins/deussixik.material-theme.toml`

```toml
repository = "https://github.com/DeusSixik/openidea-material-theme"

[[versions]]
version = "0.1.0"
package = "https://github.com/DeusSixik/openidea-material-theme/releases/download/v0.1.0/deussixik.material-theme-0.1.0.oiplugin"
sha256 = "9aec56a6d9f2f09244aa019ebecfc355831bd8b678077adf6b12ac44da03b48f"
```

The registry checks the package signature, hash, and compatibility before merging. After the pull request is approved and merged, OpenIDEA's marketplace index is updated automatically.

## Publish an update

Increase `version` in `plugin.toml`, update `change-notes`, package and sign the release, upload it to a matching GitHub release, then add a new `[[versions]]` entry with its package URL and SHA-256 to `plugins/deussixik.material-theme.toml` in the registry.
