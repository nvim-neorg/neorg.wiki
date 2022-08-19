# GTD UI module
Nicely displays GTD related information.

## Overview

This module is like a sub-module for `core.gtd.base`, exposing public functions to display nicely aggregated stuff like tasks and projects.

## Configuration
This module exposes no customization options.
## Keybinds
- [`<CR>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L106) - Keys for closing the current display
- [`<Esc>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L110) - *No description*
- [`e`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L112) - *No description*
- [`<Tab>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L113) - *No description*

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.gtd.ui"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.gtd.ui` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.gtd.ui` exposes. All of these functions reside in the `public` table.

- `display_messages`
- `display_today_tasks`
- `get_data_for_views`
- `edit_task_at_cursor`
- `show_capture_popup`
- `show_views_popup`
- `display_waiting_for`
- `display_contexts`
- `display_someday`
- `edit_task`
- `percent`
- `display_weekly_summary`
- `percent_string`
- `display_all_tasks`
- `display_projects`
- `get_callback`
- `display_unclarified`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.12**.
The current Neorg version is **0.0.12**.

### Imports
- [`core.gtd.ui.displayers`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/ui/displayers.lua)
- [`core.gtd.ui.helpers`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/ui/helpers.lua)
- [`core.gtd.ui.views_popup`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/ui/views_popup.lua)
- [`core.gtd.ui.edit_popup`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/ui/edit_popup.lua)
- [`core.gtd.ui.capture_popup`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/ui/capture_popup.lua)

### Requires
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.gtd.helpers`](https://github.com/nvim-neorg/neorg/wiki/GTD-helpers) - Nice helpers for GTD modules.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.

### Required by
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
