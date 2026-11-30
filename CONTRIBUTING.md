# Contributing map updates

Target pull requests at `development`.

1. Save your Mudlet map as the binary file `map` and add or replace `Map/map`.
2. Add a short description to `Map/changelog.txt`.
3. Increase the number in `Map/version.txt` by one.
4. Describe the affected areas in the pull request.

The first upload initializes the map. Once it is on `development`, subsequent
updates receive the textual and visual diffs. The shared platform generates the
JSON exports and explorer automatically after merge.
