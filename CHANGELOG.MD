# 📋 Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

---

## `[1.5.0.1]` - 2026-12-22

### 🔧 Fixed

- **Bundled OJS plugins**: Plugin directories whose files are already listed in the official **core** baseline are no longer queued for a separate gallery plugin hash download, which avoids spurious 404 errors and false **Added** reports for built-in plugins (for example reports, themes, TinyMCE).
- **Missing plugin baseline**: When no per-plugin JSON exists on the hash repository, changed files under that plugin are compared against the **core** baseline instead of being reported entirely as new files.

### ✨ Changed

- **Application-aware baselines**: Hash repository URLs and on-disk cache IDs now follow the running application (`ojs`, `omp`, or `ops`), including correct core JSON names (`core/ojs-<version>.json`, and the equivalents for OMP/OPS), instead of a fixed `ojs/` path.
- **Cache housekeeping**: Orphaned baseline cache cleanup uses the same application-prefixed core cache key as downloads, so stale entries are removed reliably after upgrades.

---

## `[1.5.0.0]` - 2026-08-06

### 🚀 Key features

- **Core File Integrity Scanning**: Introduced the core functionality to scan and compare installation files against official checksums to detect changes.
- **Plugin Validation**: The ability to validate plugin files against their specific hash baselines to reduce false-positive reports.
- **Email Alerts for Discrepancies**: Implemented automatic email notifications sent to the site contact when any modified, added, or deleted files are detected.
- **Configurable Exclusion List**: An option for administrators to add a list of files or directories to be ignored during the scan.
- **Scheduled Automatic Scans**: The ability to run scans automatically based on a predefined schedule.
- **Baseline Caching**: The system caches downloaded hash baselines to reduce repetitive requests to external servers.
- **Configurable scan time**: The daily scan hour is now selectable from the plugin's Settings UI (a 00:00–23:00 dropdown, server time), instead of being hardcoded to 03:00 in the source code. Defaults to 03:00 if never configured.
