# GTD Queries module
Gets tasks, projects and useful information for the GTD system.

## Overview

Custom gtd queries, that respect the neorg GTD specs (`:h neorg-gtd-format`)

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.gtd.queries"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.gtd.queries` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.gtd.queries` exposes. All of these functions reside in the `public` table.

- `insert`
- `starting_after_today`
- `delete`
- `add_metadata`
- `modify`
- `create`
- `date_converter`
- `diff_with_today`
- `update`
- `get`
- `sort_by`
- `get_end_document_content`
- `get_at_cursor`
- `get_end_project`
- `get_tag`

### Examples
#### Get all tasks and projets from buffer
```lua
local buf = 1 -- The buffer to query informations

local queries = module.required["core.gtd.queries"]

local tasks = queries.get("tasks", { bufnr = buf })
local projects = queries.get("projects", { bufnr = buf })

print(tasks, projects)
```


## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.15**.

### Imports
- [`core.gtd.queries.helpers`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/queries/helpers.lua)
- [`core.gtd.queries.retrievers`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/queries/retrievers.lua)
- [`core.gtd.queries.creators`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/queries/creators.lua)
- [`core.gtd.queries.modifiers`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/gtd/queries/modifiers.lua)

### Requires
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.gtd.helpers`](https://github.com/nvim-neorg/neorg/wiki/GTD-helpers) - Nice helpers for GTD modules.

### Required by
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
