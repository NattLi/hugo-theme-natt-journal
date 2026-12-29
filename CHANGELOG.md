# Changelog

Changes to Moss Journal are recorded here. Releases use semantic versioning.

[中文变更记录](CHANGELOG.zh-CN.md)

## Unreleased

## 0.1.1 · 2026-12-29

- Rename the theme display name to Moss Journal while keeping the module path.
- Refresh the example homepage and preview images.
- Clarify the design differences from Stack and use an absolute preview image URL for the Hugo Themes directory.
- Declare the Hugo Extended requirement and correct the original author metadata.

## 0.1.0 · 2026-12-29

See the [release notes](docs/releases/v0.1.0.md).

### Added

- Journal homepage with a responsive image grid, optional featured post, and links to categories and tags.
- Navigation, article styles, light and dark palettes, configurable avatar and image radius.
- Responsive image sizes for processable homepage images and optional `imageAlt` text.
- English and Chinese translations, including pagination labels.
- Example site with archives, search, sample posts, and original illustrations.
- Hugo Module configuration using Stack v4.0.2, GPL license and attribution, and English and Chinese installation guides.
- Demo homepage screenshot and thumbnail with source attribution.

### Changed

- Keep the Stack page head extension available and configure related posts to include newer articles and sort matches by date distance.
- Derive card and article colors from the configured journal palette.

### Fixed

- Support Hugo 0.157 by using compatible language fields in the page and RSS templates.
- Improve the mobile intro label layout and respect reduced motion for page transitions.
- Handle RSS feeds with no pages.

See the [roadmap](ROADMAP.md) for planned work.
