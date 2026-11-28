# TrendMD Widget Plugin for OJS

[Türkçe](README_TR.md)

Integrates the [TrendMD](https://www.trendmd.com/) article recommendation widget into OJS 3.3 journal article pages.

No template editing required — enter your journal's TrendMD identifier and the plugin handles the rest.

## Screenshots

### Plugin Settings
![Plugin Settings](screenshots/trendmdsettings.png)

### TrendMD Widget on Article Page
![TrendMD Widget](screenshots/trendmdfront.png)

## Features

- **Simple Setup** — Enter your journal's TrendMD UUID. No code pasting, no template modifications.
- **Automatic Integration** — Loads `trendmd.min.js` with the correct `data-trendmdconfig` in the page header and places the `#trendmd-suggestions` container at your chosen position.
- **Per-Journal Configuration** — Each journal context stores its own TrendMD identifier, fully supporting multi-journal OJS installations.
- **Configurable Position** — Place the widget below the abstract, in the sidebar, or in the page footer.
- **UUID Validation** — Built-in validation button checks the identifier format before saving.
- **Placeholder Mode** — When no identifier is configured, signed-in journal managers see a notice at the widget position, so they can verify placement before going live. Other visitors see nothing.
- **Custom CSS Class** — Add your own class to the widget wrapper for theme-specific styling.
- **Bilingual Interface** — English and Turkish. In any other interface language the plugin's texts appear in English.

## Requirements

- OJS 3.3 (3.3.0.x). OJS 3.4 and 3.5 are not supported.
- PHP 7.4 – 8.2
- A [TrendMD](https://www.trendmd.com/) account with a journal identifier

## Installation

1. Download the latest release from [GitHub Releases](https://github.com/ojs-services/trendMDojs/releases)
2. Go to **Settings → Website → Plugins → Upload A New Plugin**
3. Upload the `.tar.gz` file
4. Enable the plugin under **Generic Plugins**

For manual installation, extract the archive to `plugins/generic/trendMDojs/`.

## Configuration

1. Enable the plugin and click **Settings**
2. Enter your journal's **TrendMD Identifier** (UUID)
3. Click **Validate Identifier** to verify the format
4. Select a **Widget Position**
5. Click **OK** to save

The widget will appear on article pages once a valid identifier is saved.

## How It Works

| Component | Managed By |
|-----------|-----------|
| `<script defer src="trendmd.min.js" data-trendmdconfig="...">` | Plugin (automatic) |
| `<div id="trendmd-suggestions"></div>` | Plugin (at chosen position) |
| Journal UUID | Administrator (one-time setup) |

## Widget Positions

| Option | OJS Hook | Description |
|--------|----------|-------------|
| Article Summary | `Templates::Article::Main` | Below the abstract (default) |
| Article Details | `Templates::Article::Details` | Sidebar area |
| Page Footer | `Templates::Article::Footer::PageFooter` | Bottom of the article page |

Each position needs a theme that calls the listed hook on the article page. If the widget does not appear at a position, the active theme does not call that hook; choose another position.

## Multi-Journal Support

Each journal in an OJS installation stores its own TrendMD identifier independently. Configure each journal through its own plugin settings.

## Compatibility

OJS 3.3.x on PHP 7.4, 8.0, 8.1 and 8.2. Works with any theme that calls the standard OJS article page hooks (see Widget Positions).

## Troubleshooting

If a text of the plugin appears as `##plugins.generic.trendMDojs…##` after you installed an older version over a newer one, clear the data cache (Administration → Clear Data Caches).

## License

GNU General Public License v3. See the `docs/COPYING` file of your OJS installation or <https://www.gnu.org/licenses/gpl-3.0.html>.

## Support

- [GitHub Issues](https://github.com/ojs-services/trendMDojs/issues)
- [OJS Services](https://ojs-services.com)

Developed by **OJS Services**
