# Journal module for Neorg
Easily create files for a journal.

## Overview
How to use this module:
This module creates five commands.
- `:Neorg journal today`
- `:Neorg journal yesterday`
- `:Neorg journal tomorrow`
With this commands you can open the config files for the dates.
- `Neorg journal custom`
This command requires a date as an argument.
The date should have to format yyyy-mm-dd.
- `:Neorg journal template`
This command creates a template file which will be used whenever a new journal entry is created.
- `:Neorg journal toc update`
This command creates or updates a TOC file containing all the entries located in the journal folder, named after the workspace index.
- `:Neorg journal toc open`
This command opens the TOC file without updating it.

## Configuration

<dl>
<dt>
workspace
</dt>

<dd>
which workspace to use for the journal files, default is the current

  Default value: `nil`
</dd>
</dl>


<dl>
<dt>
journal_folder
</dt>

<dd>
the name for the folder in which the journal files are put

  Default value: `"journal"`
</dd>
</dl>


<dl>
<dt>
strategy
</dt>

<dd>
The strategy to use to create directories
can be "flat" (2022-03-02.norg), "nested" (2022/03/02.norg),
a lua string with the format given to `os.date()` or a lua function
that returns a lua string with the same format.

  Default value: `"nested"`
</dd>
</dl>


<dl>
<dt>
template_name
</dt>

<dd>
the name of the template file

  Default value: `"template.norg"`
</dd>
</dl>


<dl>
<dt>
use_template
</dt>

<dd>
use your journal_folder template

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
toc_format
</dt>

<dd>
formatter function used to generate the toc file
receives a table that contains tables like { yy, mm, dd, link, title }
must return a table of strings

  Default value: `nil`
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
  ["core.norg.journal"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.journal` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.journal` exposes. All of these functions reside in the `public` table.

No public functions exposed.

### Examples
#### Changing TOC format to divide year in quarters
```lua
-- In your ["core.norg.journal"] options, change toc_format to a function like this:
```

#### toc_format
```lua
-- Convert the entries into a certain format
```


## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.17**.

### Imports
This module does not import any other files.

### Requires
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
