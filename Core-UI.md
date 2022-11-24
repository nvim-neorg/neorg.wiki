# Module for managing and displaying UIs to the user.
A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.

## Overview

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.ui"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.ui` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.ui` exposes. All of these functions reside in the `public` table.

- `invoke_key_in_selection`
- `delete_window`
- `create_prompt`
- `apply_buffer_options`
- `begin_selection`
- `create_vsplit`
- `create_split`
- `create_norg_buffer`
- `get_window_size`
- `create_display`
- `apply_custom_options`

### Examples
#### Create a selection popup
```lua
-- Creates the buffer
```

#### title
```lua
return self:text(text, "@text.title")
```


## Extra Info
### Version
This module supports at least version **0.0.17**.
The current Neorg version is **0.0.17**.

### Imports
- [`core.ui.selection_popup`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/ui/selection_popup.lua)
- [`core.ui.text_popup`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/ui/text_popup.lua)

### Requires
This module does not require any other modules to operate.

### Required by
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.neorgcmd.commands.module.list`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-List) - List loaded modules.
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
