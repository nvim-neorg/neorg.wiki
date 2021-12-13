# GTD UI module

## Summary
Nicely displays GTD related information.

## Overview

This module is like a sub-module for `core.gtd.base`, exposing public functions to display nicely aggregated stuff like tasks and projects.

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.gtd.ui"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.gtd.ui` to your liking.

### Configuration
No configuration provided
## Developer Usage
### Public API
This segment will detail all of the functions `core.gtd.ui` exposes. All of these functions reside in the `public` table.

- `percent`
- `edit_task_at_cursor`
- `display_waiting_for`
- `edit_task`
- `show_capture_popup`
- `display_contexts`
- `display_someday`
- `show_views_popup`
- `display_today_tasks`
- `display_weekly_summary`
- `display_projects`
- `percent_string`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.8**.

### Imports
- [`core.gtd.ui.displayers`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/gtd/ui/displayers.lua)
- [`core.gtd.ui.views_popup_helpers`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/gtd/ui/views_popup_helpers.lua)
- [`core.gtd.ui.edit_popup_helpers`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/gtd/ui/edit_popup_helpers.lua)
- [`core.gtd.ui.selection_popups`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/gtd/ui/selection_popups.lua)

### Requires
- `core.ui` - undocumented module
- `core.keybinds` - undocumented module
- `core.norg.dirman` - undocumented module
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- `core.integrations.treesitter` - undocumented module
- `core.mode` - undocumented module
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
