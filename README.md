# Quick Commands for Firefox

![Firefox](https://img.shields.io/badge/Firefox-blue.svg?logo=firefoxbrowser)
![Javascript](https://img.shields.io/badge/Javascript-HTML-blue)
![License](https://img.shields.io/badge/License-GPLv3-lightgrey)

A try to simulate Vivaldi's Quick Commands functionality in Firefox.

---
> [!IMPORTANT]
> Generated with **Copilot**.
> 
> I've double-checked it and didn't see any time bombs or random connects to its Microslop overlords but still feel it should be clearly stated.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Future Improvements](#future-improvements)
- [Privacy](#privacy)
- [Limitations](#limitations)
- [Changes in v0.2.1](#changes)
- [License](#license)

---

## Features
 
For now, it can:
- Navigate to provided URLs.
- Search with all available search engines via bangs.
- - Due to Firefox Limitation, you'll need to set the bangs explicitly in the add-on.
- Search through open tabs.
- Search through recently closed tabs.
- Search through bookmarks.
- Search through history.
- Has calculator functionality.
- Has a, limited, commands chain functionality.

### Other features
Fuzzy ranking, category grouping, arrow navigation, theme and density settings, chain editing/dry run/testing, optional permissions, JSON import/export.


## Requirements

- Minimum Firefox version 142.

---

## Installation

### Firefox Addons Page

https://addons.mozilla.org/en-GB/firefox/addon/quick-commands-for-firefox/

---

## Future Improvements

Possible, but unlikely, next features:

- Favicons support.
- Thumbnail support.

---

## Privacy
No analytics, telemetry, remote scripts or browsing-data uploads. Web searches send queries to the chosen engine, and navigation contacts the destination. Imported chains do not run automatically. HTTP(S) navigation only.

---

## Limitations
- Native address bar search keyword mappings and bookmark descriptions are not exposed by Firefox's extension APIs.
- Floating palette is a separate OS-level popup window, not a browser chrome overlay. Some Firefox search operations may open their results relative to the focused floating window.
- Dry run validates chains; it does not simulate browser state. No chain cancellation UI yet.

---

## Changes in 0.2.1
- **Settings > Window & Popup > When pressing shortcut** now controls the keyboard shortcut: Toolbar popup or Floating palette. Toolbar icon still opens the toolbar popup. Shortcut defaults to Ctrl+Shift+Space, but Firefox may reserve it; use Firefox's extension shortcut manager if needed.
- **Exact match auto-selection**: entering a complete chain name, bookmark title, tab title, history title, or closed-tab title selects that matching result even if the default web-search row is displayed above it. Enter executes the selected row. URL Navigate remains the first displayed row when input is recognized as an address.
- Existing settings key and extension ID are retained for local configuration compatibility.

---

## License

This project is provided under the GPLv3 license.


