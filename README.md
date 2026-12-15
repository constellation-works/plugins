# Constellation plugins

This is the official plugin catalog for the [Constellation CLI](https://github.com/constellation-works/constellation-cli). It starts with no official plugins or third-party listings.

Fetch the catalog and see the directory of third-party catalogs with these commands.

```sh
constellation catalog fetch official
constellation catalog list --listed
```

A listing helps people find a catalog. It implies no code review or endorsement. You choose which catalogs to add.

## Publish an Orbit plugin

1. Publish the plugin in a Git repository with its `.orbit-plugin/plugin.yaml` manifest. Run `orbit plugin validate` in the plugin repository.
2. Create a Git catalog. It can live in the same repository. Copy [catalog.toml](catalog.toml), replace the name, owner and contact with your own, and add a file named `plugins/<plugin-name>.toml`. Follow the [plugin entry format](https://github.com/constellation-works/constellation-cli/blob/agent-main/docs/design/constellation-cli/2_design.md#what-a-catalog-is). Pin each version to a full Git revision and declare its requirements and permissions.
3. Check a local clone with `constellation catalog add my-catalog /absolute/path/to/catalog --dry-run`. Check each reported digest against the release you intend to publish. Correct rejected entries and repeat until the check passes.
4. Push the catalog and share its Git URL. Users can add it directly with `constellation catalog add my-catalog <url>`.

## Request a listing

Open a pull request that appends one table to [listed.toml](listed.toml). Replace the example values with your catalog's name, owner and publicly readable Git URL. Use a unique lowercase name with letters, digits and single hyphens. Start with a letter and end with a letter or digit. The name `official` is reserved.

```toml
[[catalog]]
name = "my-catalog"
owner = "Example Tools"
url = "https://github.com/example/my-catalog.git"
```

Include the dry-run result in your pull request. Leave credentials and local paths out of the submission.
