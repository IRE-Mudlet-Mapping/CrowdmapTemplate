# Crowdmap Template

Use this repository as a GitHub template for a Mudlet crowdmap. The
[Crowdmap Platform](https://github.com/IRE-Mudlet-Mapping/CrowdmapPlatform)
provides validation, diffs, exports, and the explorer through shared workflows.

## Set up a new crowdmap

1. Use **Use this template** to create the repository. Set its default branch
   to `development`.
2. In [`crowdmap.json`](crowdmap.json), replace `your-game` with a lowercase
   game ID and `Your Game Map` with the title to show in the explorer.
   Keep `Map/map` as the map source. Optional branding and game-specific
   plugins are documented in the [platform configuration guide](https://github.com/IRE-Mudlet-Mapping/CrowdmapPlatform#consumer-configuration).
   The shared workflows and explorer use the repository and game configuration
   automatically.
3. Configure the repository or organization Actions policy to allow
   `pull_request_target` for the exact caller paths
   `.github/workflows/danger.yaml`, `.github/workflows/json-diff.yml`, and
   `.github/workflows/show-map-diffs.yml`. Confirm the policy applies to the
   new repository. [GitHub Actions policy setup](https://docs.github.com/en/actions/how-tos/administer/control-workflow-execution)
4. For visual diff images, make `CLOUDINARY_NAME`, `CLOUDINARY_KEY`, and
   `CLOUDINARY_SECRET` available through organization or repository
   Actions secrets. Visual diff can post its report without Cloudinary.
5. Open the [first map PR](CONTRIBUTING.md) against `development`. Add
   `Map/map`, increment `Map/version.txt` from 0 to 1, and update the
   changelog. Danger validates the upload. The diff workflows skip until
   there is a base map to compare against.
6. Merge the first map. **Publish map artifacts** publishes the shared explorer
   and map downloads to `gh-pages`. In GitHub Pages settings, select
   **Deploy from a branch**, `gh-pages`, and **/ (root)**. Maintainers can
   dispatch **Publish map artifacts** manually from `development`.

## Protect the default branch

Once the workflows are available, require one approving review and the
`validate / danger` and `validate / validate` GitHub Actions checks on
`development`. To use shared Dependabot auto-merge, enable repository
auto-merge and squash merging, and allow GitHub Actions to create and approve
pull requests. Dependabot tracks changes to the GitHub Actions references.

For map contributions, see [Contributing map updates](CONTRIBUTING.md).

Verification fixture for the mapless workflow path.
