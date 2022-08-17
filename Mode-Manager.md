# Mode manager for Neorg
Modes are a way of isolating different parts of Neorg based on the current mode.

## Overview
- To add a mode to core.mode, use the public `add_mode("my-mode-name")`.
- To set the current mode, use the public `set_mode("my-mode-name")`.
- To retrieve the *current* mode name, use `get_mode()`.
- To retrieve the *previous* mode name, use `get_previous_mode()`.
- To retrieve *all* modes, use `get_modes()`.

If `core.neorgcmd` is loaded, `core.mode.public.add_mode()` also updates the autocompletion for the :Neorg mode command,
which can be used by the user to switch modes.

## Configuration

<dl>
<dt>
current_mode
</dt>

<dd>
Stores the current mode

  Default value: `"norg"`
</dd>
</dl>


<dl>
<dt>
previous_mode
</dt>

<dd>
Stores the previous mode

  Default value: `"norg"`
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.mode"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.mode` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.mode` exposes. All of these functions reside in the `public` table.

- `set_mode`
- `get_modes`
- `add_mode`
- `set_previous_mode`
- `get_previous_mode`
- `get_mode`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.12**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
