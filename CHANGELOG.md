# Changelog

## 2.1.0.2 — 2026-11-28 — OJS 3.3

- English fallback: in an interface language the plugin has no translation for, its texts appear in English instead of `##key##`. Only this plugin's own texts are affected.
- After an upgrade the plugin's new and changed texts show at once (its compiled language files are refreshed when its translation files change).
- `version.xml` declares the supported OJS line (`3.3.0.x`).
- README: website link corrected.

## 2.1.0.1 — 2026-10-04 — OJS 3.3

- The "no identifier configured" placeholder on article pages is now shown only to signed-in journal managers and site administrators. Other visitors get no output until an identifier is saved.
- Settings form: choosing "Cancel" in the "save without an identifier?" prompt now really cancels the save.
- No more PHP 8.1+ deprecation notices (`trim(): Passing null`) on article pages before the settings are saved for the first time.
- Texts placed inside the settings form's JavaScript are escaped.
- README: Turkish / English cross links, licence link corrected. CHANGELOG added.

## 1.0.0.0 — 2026-02-11 — OJS 3.3

- Initial release.
