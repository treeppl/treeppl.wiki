This page is a semi-informal checklist of the tasks to complete to cut a release. Note that the compiler itself is not intended to be user-facing, thus these instructions culminate in new releases for `treeppl-python` and `treepplr`, _not_ for `treeppl` itself.

1. Update the `treeppl` repo version.
   1. Increment the version number in `misc/packaging/treeppl-unwrapped.nix` appropriately.
   2. Update locked versions of dependencies by running `nix flake update --flake ./misc/packaging miking miking-dppl`.
   3. Create a commit.
   4. Build the self-contained `.tar.gz` packages by running `nix build ./misc/packaging#tpplc-tmp-tar-gz` on intel linux and mac, and arm mac.
   5. Push the commit to GitHub.
   6. Create a [new release](https://github.com/treeppl/treeppl/releases/new)
      1. Upload the built `.tar.gz` packages.
      2. Use `v<version>` as the naming scheme.
2. Run the [benchmarking suite](https://github.com/treeppl/tppl-benchmark-suite/)
   1. Collect the data via `collect/run.fish <version>.zip --config-file collect/config.fish`
      * Run on Mac minis at KTH (intel linux and mac, and arm mac)
   2. Create a [new release](https://github.com/treeppl/tppl-benchmark-suite/releases/new)
      1. Upload `<version>.zip`.
      2. Use `v<version>` as the naming scheme.
3. Update the changelog on the website (change the `Unreleased` heading to the new version, then create a new `Unreleased` heading with the same subheadings, but empty).
   * Use the `check-changelog.fish` script in the website repository to collect and list unmentioned PRs.
4. Update and release [`treeppl-python`](https://github.com/treeppl/treeppl-python).
   1. Update the version number in `misc/packaging/treeppl-python.nix`.
   2. Update the locked versions of dependencies by running `nix flake update --flake ./misc/packaging treeppl`.
   3. Create a commit.
   4. Build the wheels by running `nix build ./misc/packaging#treeppl-python` on intel linux and mac, and arm mac.
   5. Push the commit to GitHub.
   6. Create a [new release](https://github.com/treeppl/treeppl-python/releases/new)
      1. Upload the built wheels.
      2. Use `v<version>` as the naming scheme.
      3. Add the changelog for the new version from the website.
   7. Update links to the current version of the wheels and version numbers on [the treeppl webpage](https://github.com/treeppl/treeppl.github.io).
5. Update and release [`treepplr`](https://github.com/treeppl/treepplr).
   1. TODO
