# ToC Generation
Generates a Table of Content from the Neorg file.

## Overview
In order to use this feature, just add a `= TOC` at some place, and call:

- `:Neorg toc split` to generate a split in the side of your Toc (Table of Contents)
- `:Neorg toc inline` to generate a Toc right below the `= TOC` insertion
- `:Neorg toc toqflist` to send the table of contents to your quickfix list


## Configuration

<dl>
<dt>
close_split_on_jump
</dt>

<dd>
If you use `default_toc_mode = "split"`, you can decide if you want the toc to persist until you close it.
Else, it'll close automatically when following a link

  Default value: `false`
</dd>
</dl>


<dl>
<dt>
toc_split_placement
</dt>

<dd>
Where to place the TOC (`"left"`/`"right"`)

  Default value: `"left"`
</dd>
</dl>

## Keybinds
- [`<CR>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L90) - Keys for closing the current display
- [`<Esc>`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L98) - *No description*

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.qol.toc"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.qol.toc` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.qol.toc` exposes. All of these functions reside in the `public` table.

- `close`
- `follow_link_toc`
- `find_toc`
- `toqflist`
- `generate_toc`
- `display_toc`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.15**.
The current Neorg version is **0.0.15**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
This module isn't required by any other module.
