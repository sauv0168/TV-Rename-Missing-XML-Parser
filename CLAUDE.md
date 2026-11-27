# TV Rename Missing XML Tool

## Architecture

## Controllers

- **TVRenameXMLController**: XML parsing and data transformation
- **UserSettingsController**: Settings persistence (JSON)
- **UserSettingsValidator**: Startup validation of user and default settings
- **ShowController**: Show operations (add, sort, search title logic)
- **SearchController**: Search filtering, show ignored/specials toggles, delay timer
- **MainController**: Orchestrates workflow, event handlers
- **WebController**: URL/browser opening
- **TreeViewController**: TreeView display and filtering
- **LogController**: Logging/warnings at startup

## Configuration

All configuration belongs in `settings.default.json`. Never hardcode values. Pattern:
1. Add property to `GeneralSettings` class (`Entities\SettingsModels.cs`)
2. Add accessor property to `UserSettingsController`
3. Add default value to `settings.default.json`
