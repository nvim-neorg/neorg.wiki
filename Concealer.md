# Concealer Module for Neorg

## Summary
Enhances the basic Neorg experience by using icons instead of text.

## Overview
This module handles the iconification and concealing of several different
syntax elements in your document.

It's also directly responsible for displaying completion levels
in situations like this:
```norg
* Do Some Things
- [ ] Thing A
- [ ] Thing B
```

Where it will display this instead:
```norg
* Do Some Things (0 of 2) [0% complete]
- [ ] Thing A
- [ ] Thing B
```

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.concealer"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.concealer` to your liking.

### Configuration
No public configuration
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.concealer` exposes. All of these functions reside in the `public` table.

- `_set_extmark`
- `trigger_icons`
- `clear_icons`
- `trigger_completion_levels`
- `clear_completion_levels`
- `foldtext`
- `trigger_highlight_regex_code_block`
- `toggle_markup`
- `trigger_code_block_highlights`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
- [`core.norg.concealer.preset_basic`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/norg/concealer/preset_basic.lua)
- [`core.norg.concealer.preset_varied`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/norg/concealer/preset_varied.lua)
- [`core.norg.concealer.preset_diamond`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/norg/concealer/preset_diamond.lua)
- [`core.norg.concealer.preset_safe`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/norg/concealer/preset_safe.lua)
- [`core.norg.concealer.preset_brave`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/norg/concealer/preset_brave.lua)

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Integrations-Treesitter) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
