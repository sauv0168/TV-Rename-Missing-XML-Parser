# Project Charter

## Overview

TV Rename Missing XML Tool is a Windows desktop application that helps users manage TV shows with missing episodes by parsing XML files and displaying them in an organized, searchable interface. Users can track missing episodes, manage show metadata, and integrate with torrent sites for easy discovery.

## Mission

Provide a simple, efficient tool for TV show enthusiasts to identify and track missing episodes across their collection.

## Business Objectives

- Enable quick identification of missing episodes
- Reduce manual work in tracking show metadata
- Provide searchable, sortable interface for episode discovery
- Support integration with popular torrent sites

## Project Scope

### User Interface Pages

#### Main Window
- [x] Load XML Button
  - [x] Opens file picker and loads new XML file
- [x] Reload XML Button
  - [x] Refreshes tree from current XML file
- [x] TreeView Display
  - [x] Shows displayed alphabetically by title
  - [x] Each show expandable to reveal episodes
  - [x] Episode display format: "S##E## Name (N days)" example: "S01E05 - Pilot (3)"
  - [x] Displays message "Load XML file to view results" when empty
- [x] Search Textbox
  - [x] Searches using show title
  - [ ] If Clean Title is set, searches both Clean Title and original Title
  - [x] Case-insensitive matching
  - [x] Empty search shows all shows
- [x] Age Textbox
  - [x] Numeric input for maximum episode age in days
  - [x] Up/Down spinner buttons to increment/decrement
  - [x] Empty or 0 shows all episodes
  - [x] If any episode within age range, shows all episodes for that show
- [x] Ignored Button
  - [x] Text shows "Show Ignored" when ignored episodes are hidden
  - [x] Text shows "Hide Ignored" when ignored episodes are shown
  - [x] Toggles visibility of ignored episodes
- [x] Specials Button
  - [x] Text shows "Show Specials" when special episodes are hidden
  - [x] Text shows "Hide Specials" when special episodes are shown
  - [x] Toggles visibility of special episodes (S00)
- [x] Log Button
  - [x] Displays startup warnings and diagnostics
- [x] Help Button
  - [x] Displays keyboard shortcuts guide

#### Episode Ignore Feature
- [x] Toggle via D key on selected episode in TreeView
- [x] Ignored episodes removed from tree display
- [x] Show removed from tree when all of its episodes are ignored
- [ ] Toggle ignore for a whole show via D key on the selected show
- [x] Show Ignored filter reveals ignored episodes marked with "*"
- [x] Ignore flag persisted to JSON with episode season/number
- [x] Un-ignoring removes episode from JSON if no other show settings

#### Show Settings Form
- [x] Clean Title textbox: custom display name override
- [x] Torrent Site dropdown: per-show site selection
- [x] Changes persist to JSON when form closes
- [ ] Auto-update Clean Title on load: if the XML show title changes, generate a new Clean Title and let the user choose old or new

#### Log Form
- [x] Displays validation warnings from startup
- [x] Displays diagnostic messages
- [x] Scrollable list of entries

#### Keyboard Shortcuts
- [x] SHIFT: Open Show Settings for selected show
- [x] ALT: Launch torrent site search for selected item
- [x] D: Toggle ignore flag on selected episode
- [x] CTRL+C: Copy show/episode text to clipboard
- [ ] Shortcut to copy with or without the episode name (key combo to be decided)

### Core Features

#### General
- [x] Parse TV Rename XML format files (including network paths)
- [x] Display shows and episodes in hierarchical TreeView
- [x] Edit Clean Title (IMDB ID is read from the XML)
- [x] Persist settings to JSON file with smart backup on schema changes
- [x] Support custom browser configuration with fallback to system default
- [x] Track activity and auto-set search defaults
- [ ] Configurable default settings for show ignore and specials visibility

#### Technical
- [x] .NET Framework 4.8.1 with WinForms
- [x] System.Text.Json for settings serialization
- [x] System.Xml.Linq for XML parsing
- [ ] Proper parameter validation and error handling

### Out of Scope

- Automatic episode download
- Database backend (JSON file only)
- Web interface
- Background search threading (deferred)

## Resources

Solo developer project. Windows 11 development environment.
