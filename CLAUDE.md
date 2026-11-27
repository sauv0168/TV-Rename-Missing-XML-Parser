# CLAUDE.md - TV Rename Missing XML Tool

## Shared rules

This project's file structure replaces the one in `D:\dev\projects\CLAUDE.md`.

@~/.claude/rules-optional/task-rules.md

## Project rules

### Architecture

#### Controllers

- **TVRenameXMLController**: XML parsing and data transformation
- **UserSettingsController**: Settings persistence (JSON)
- **UserSettingsValidator**: Startup validation of user and default settings
- **ShowController**: Show operations (add, sort, search title logic)
- **SearchController**: Search filtering, show ignored/specials toggles, delay timer
- **MainController**: Orchestrates workflow, event handlers
- **WebController**: URL/browser opening
- **TreeViewController**: TreeView display and filtering
- **LogController**: Logging/warnings at startup

### Configuration

All configuration belongs in `settings.default.json`. Never hardcode values. Pattern:
1. Add property to `GeneralSettings` class (`Entities\SettingsModels.cs`)
2. Add accessor property to `UserSettingsController`
3. Add default value to `settings.default.json`

### Forms

Form .cs files should basically just have calls to controller methods, with
the exception of checking form state before an action.

**Why:** Separation of concerns — forms are UI, controllers are logic. This
keeps business logic testable and maintainable.

**How to apply:** When a form needs to read/write data, call a controller
method rather than directly accessing model objects. The form can check its
own state (e.g., `if (this.ddlSite.SelectedIndex == 0)`) before calling the
appropriate controller method.

### Namespace Changes

When moving files or updating namespaces, use Visual Studio's refactoring
tools rather than manual text edits.

**Why:** VS automatically updates all references, usages, and imports
throughout the solution. Manual edits risk breaking references.

**How to apply:** Right-click the class/file → Rename or Edit Namespace in
context menu. VS handles the cascading updates.

### Method Comments

**Use block comments for method documentation:**

```csharp
/// <summary>
/// Brief description of what fires when.
/// </summary>
private void ButtonName_Click(object sender, EventArgs e)
{
    // method body
}
```

NOT single-line comments (`//`). Every method needs proper documentation in
block comment format.

**Why:** Consistent style, matches C# conventions, enables IntelliSense
tooltips.

**Example:** KeyUp event fires after the key is released and the character is
added to the control.
