# Generate Neorg metadata

## Summary
A Neorg module for generating document metadata automatically.

## Overview
    File: Metagen
    Title: Generate Neorg metadata
    Summary: A Neorg module for generating document metadata automatically.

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
  ["core.norg.esupports.metagen"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.esupports.metagen` to your liking.

### Configuration
- `type`

One of "none"|"auto"|"<some-keybind>"

```lua
"auto"
```
- `tab`

How to generate a tabulation inside the `@document.meta` tag

```lua
function()
        if not vim.opt_local.expandtab then
            return "	"
        else
            return string.rep(" ", vim.opt_local.tabstop:get())
        end
    end
```
- `delimiter`

Custom delimiter between tag and value

```lua
": "
```
- `template`

Custom template to use for generating content inside `@document.meta` tag

```lua
{
  {
"title",
function()
 return vim.fn.expand("%:p:t:r")
end,
  },
  { "description", "" },
  { "authors", require("neorg.external.helpers").get_username },
  { "categories", "" },
  {
"created",
function()
 return os.date("%Y-%m-%d")
end,
  },
  { "version", require("neorg.config").version },
}
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.esupports.metagen` exposes. All of these functions reside in the `public` table.

- `inject_metadata`
- `is_metadata_present`
- `construct_metadata`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- `core.keybinds` - undocumented module
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Integrations-Treesitter) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
