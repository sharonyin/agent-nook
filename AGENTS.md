# Installing software on macOS

Use Homebrew for machine-wide CLI tools and new apps.

- For CLI tools, run `brew install <formula>`.
- For desktop apps, run `brew install --cask <cask>`.

After installing or removing a machine-wide tool or app, update `~/Developer/macbook-nook/Brewfile` to match. List only directly installed tools and apps. Omit automatic dependencies and project-specific packages.
