# TCDM Generator

HTML generator for best-of lists, especially [Best of Typst (TCDM)](https://ydx-2147483647.github.io/best-of-typst/).

It loads metadata fetched by the canonical [best-of-generator][], and generates an HTML index page.

## Usage

1. Follow [the official instruction for creating a best-of list](https://github.com/best-of-lists/best-of/blob/main/create-best-of-list.md), and trigger at least one update.

2. Run `typst init @preview/tcdm:0.0.0 typ` at the root of the project. This should create a `typ/` directory next to `projects.yaml`.

3. Edit `typ/main.typ` and replace placeholder contents with real ones.

```diff
  #let (configuration, statistics, assets, body) = load(
-   projects-data: json(placeholder.latest-history-json),
-   projects-yaml: yaml(placeholder.projects-yaml),
+   projects-data: json("/build/latest.json"),
+   projects-yaml: yaml("/projects.yaml"),
  )
```

4. Append the following to your build script, and publish the `build/` directory.

```shell
mkdir -p build

# Convert best-of-generator's python-specific CSV to JSON.
uv run typ/history_to_json.py > build/latest.json

# Generate the HTML index page. (Available localizations: en, zh.)
typst compile typ/main.typ build/index.html --root . --features html --input lang=en
```

## License

- The source code of this generator is licensed under [GPL-3.0](https://choosealicense.com/licenses/gpl-3.0/ "GNU General Public License v3.0 | Choose a License"), as some of its files originate from the canonical [best-of-generator][] (GPL-3.0).

- The example scaffold is licensed under [MIT-0](https://choosealicense.com/licenses/mit-0/ "MIT No Attribution | Choose a License") for ease of use.

Note that these licenses are different from CC BY-SA 4.0 [used by the main TCDM project](https://ydx-2147483647.github.io/best-of-typst/#License).

[best-of-generator]: https://github.com/best-of-lists/best-of-generator

## Changelog

### (unreleased)

Changed:

- Allow Maven packages to lack the `maven_latest_release_published_at` field.

  Previously, this field was fetched from [libraries.io](https://en.wikipedia.org/wiki/Libraries.io), but it was shut down on 2026-11-30. This forces the best-of-generator fork to [migrate](https://github.com/YDX-2147483647/best-of-generator/pull/10) to [ecosyste.ms](https://packages.ecosyste.ms/registries/repo1.maven.org/packages).

  However, the data for Maven packages in ecosyste.ms is very incomplete at present ([ecosyste-ms/packages#2042](https://github.com/ecosyste-ms/packages/issues/2042 "Maven Central missing-package discovery only considers artifacts in the archetype catalog · Issue #2042 · ecosyste-ms/packages")). Therefore, it is more practical to ignore silently if the data is missing.

### [0.0.4](https://typst.app/universe/package/tcdm/0.0.4) - 2026-08-26

Fixed:

- Previously, if no new items have been added since the last update, then building against a new update will trigger _error: dictionary does not contain key "new_addition"_. This is now fixed.

### [0.0.3](https://typst.app/universe/package/tcdm/0.0.3/) - 2026-07-27

Changed:

- Update cmarker [from v0.1.8 to v0.1.10](https://github.com/SabrinaJewson/cmarker.typ/compare/v0.1.8...v0.1.10) and remove an [outdated workaround for document set rules](https://github.com/SabrinaJewson/cmarker.typ/issues/56).

Fixed:

- In previous versions, deleted GitHub projects with a homepage set manually trigger _error: expected string, found none_ via `_link(p.github_url)[GitHub]`. Now these projects will be hidden correctly.

### [0.0.2](https://typst.app/universe/package/tcdm/0.0.2/) - 2026-01-16

Fixed:

- Add the missing zh translation for _Show {} hidden projects…_ at the end of each category. This text is shown only if there is at least one hidden project in the category.

### [0.0.1](https://typst.app/universe/package/tcdm/0.0.1/) - 2026-01-07

Initial release derived from the TCDM project.
