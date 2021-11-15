# The `core.norg.esupports` Module

## Summary
Module for supporting the user while editing.

## Overview

This module provides all of the most important supports to aid the user
on their note taking journey.
It currently provides custom indentation and hop functionality.

## Usage
### How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.esupports"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.esupports` to your liking.

### Configuration
- `indent_config`
```lua
{
  current = {
    enabled = true,
    heading1 = {
      enabled = true,
      indent = <function 1>,
      regex = "(%s*%*%s+)(.*)"
    },
    heading2 = {
      enabled = true,
      indent = <function 2>,
      regex = "(%s*%*%*%s+)(.*)"
    },
    heading3 = {
      enabled = true,
      indent = <function 3>,
      regex = "(%s*%*%*%*%s+)(.*)"
    },
    heading4 = {
      enabled = true,
      indent = <function 4>,
      regex = "(%s*%*%*%*%*%s+)(.*)"
    },
    heading5 = {
      enabled = true,
      indent = <function 5>,
      regex = "(%s*%*%*%*%*%*%s+)(.*)"
    },
    heading6 = {
      enabled = true,
      indent = <function 6>,
      regex = "(%s*%*%*%*%*%*%*+%s+)(.*)"
    },
    tags = {
      enabled = true,
      indent = <function 7>,
      regex = "%s*@[a-z0-9]+.*"
    }
  },
  previous = {
    enabled = true,
    headings = {
      enabled = true,
      indent = <function 8>,
      regex = "(%s*%*+%s+)(.*)"
    },
    todo_items = {
      enabled = true,
      indent = <function 9>,
      regex = "(%s*)%-%s+%[%s*[x*%s]%s*%]%s+.*"
    },
    unordered_lists = {
      enabled = true,
      indent = <function 10>,
      regex = "(%s*)%-%s+.+"
    }
  },
  realtime = {
    enabled = true,
    heading1 = {
      enabled = true,
      indent = <function 11>,
      regex = "%s*%*%s+(.*)"
    },
    heading2 = {
      enabled = true,
      indent = <function 12>,
      regex = "%s*%*%*%s+(.*)"
    },
    heading3 = {
      enabled = true,
      indent = <function 13>,
      regex = "%s*%*%*%*%s+(.*)"
    },
    heading4 = {
      enabled = true,
      indent = <function 14>,
      regex = "%s*%*%*%*%*%s+(.*)"
    },
    heading5 = {
      enabled = true,
      indent = <function 15>,
      regex = "%s*%*%*%*%*%*%s+(.*)"
    },
    heading6 = {
      enabled = true,
      indent = <function 16>,
      regex = "%s*%*%*%*%*%*(%*+)%s+(.*)"
    }
  }
}
```
- `goto_links`
```lua
true
```
- `fuzzing_threshold`
```lua
1
```
- `indent`
```lua
true
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.esupports` exposes. All of these functions reside in the `public` table.

- `indent_line`
- `locate_link`
- `create_indent`
- `goto_link`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.8**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- `core.keybinds` - undocumented module
- `core.norg.dirman` - undocumented module
- `core.scanner` - undocumented module
- `core.integrations.treesitter` - undocumented module

### Required by
This module isn't required by any other module.
