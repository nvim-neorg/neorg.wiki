# Directory manager for Neorg.
This module is be responsible for managing directories full of .norg files.

## Overview
It will provide other modules the ability to see which directories the user is in,
automatically changing directories, and other API bits and bobs that will allow things like telescope.nvim integration.

To use core.norg.dirman, simply load up the module in your configuration and specify the directories you want to be managed for you:

```lua
require('neorg').setup {
    load = {
        ["core.defaults"] = {},
        ["core.norg.dirman"] = {
            config = {
                workspaces = {
                    my_ws = "~/neorg", -- Format: <name_of_workspace> = <path_to_workspace_root>
                    my_other_notes = "~/work/notes",
                },
                index = "index.norg", -- The name of the main (root) .norg file
            }
        }
    }
}
```

To query the current workspace, run `:Neorg workspace`. To set the workspace, run `:Neorg workspace <workspace_name>`.

### Changing the current working directory
After a recent update dirman will no longer change the current working directory after switching workspace.
To get the best experience it's recommended to set the `autochdir` Neovim option.

## Configuration

<dl>
<dt>
workspaces
</dt>

<dd>
The list of active workspaces

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
index
</dt>

<dd>
The name for the index file

  Default value: `"index.norg"`
</dd>
</dl>


<dl>
<dt>
default_workspace
</dt>

<dd>
The default workspace to set whenever Neovim starts.

  Default value: `nil`
</dd>
</dl>


<dl>
<dt>
open_last_workspace
</dt>

<dd>
Whether to open the last workspace's index file when `nvim` is executed
without arguments.
May also be set to the string `"default"`, due to which Neorg will always
open up the index file for the workspace defined in `default_workspace`.

  Default value: `false`
</dd>
</dl>

## Keybinds
- [`<NeorgLeader> + nn`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L57) - Creates a new .norg file to take notes in

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.dirman"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.dirman` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.dirman` exposes. All of these functions reside in the `public` table.

- `add_workspace`
- `get_workspace_match`
- `file_exists`
- `set_closest_workspace_match`
- `touch_file`
- `set_last_workspace`
- `open_workspace`
- `get_workspace`
- `get_current_workspace`
- `get_workspace_names`
- `set_workspace`
- `sync`
- `get_norg_files`
- `open_file`
- `get_file_bufnr`
- `create_file`
- `get_workspaces`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.18**.
The current Neorg version is **0.0.18**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.
- [`core.storage`](https://github.com/nvim-neorg/neorg/wiki/Storage) - Deals with storing persistent data across Neorg sessions.

### Required by
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
- [`core.gtd.helpers`](https://github.com/nvim-neorg/neorg/wiki/GTD-helpers) - Nice helpers for GTD modules.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
