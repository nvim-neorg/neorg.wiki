# Module for managing and displaying UIs to the user.

## Summary
A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.

## Overview

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.ui"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.ui` to your liking.

### Configuration
No configuration provided
## Developer Usage
### Public API
This segment will detail all of the functions `core.ui` exposes. All of these functions reside in the `public` table.

- `create_split`
- `begin_selection`
- `get_window_size`
- `apply_custom_options`
- `test_display`
- `create_vsplit`
- `create_prompt`
- `invoke_key_in_selection`
- `create_display`
- `apply_buffer_options`
- `delete_window`
- `create_norg_buffer`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
- [`core.ui.selection_popup`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/ui/selection_popup.lua)
- [`core.ui.text_popup`](https://github.com/nvim-neorg/neorg/tree/unstable/lua/neorg/modules/core/ui/text_popup.lua)

### Requires
This module does not require any other modules to operate.

### Required by
This module isn't required by any other module.
