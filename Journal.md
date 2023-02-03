<div align="center">

# `core.norg.journal`

### Journal module for Neorg





</div>

# Overview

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

# Configuration

* <details open>
  
  <summary><code>journal_folder</code> (string)</summary>
  
  <h6>
  
  <div>
  
  The name for the folder in which the journal files are put
  
  </div>
  
  </h6>
  
  ```lua
  "journal"
  ```
  
  </details>

* <details open>
  
  <summary><code>strategy</code> (string)</summary>
  
  <h6>
  
  <div>
  
  The strategy to use to create directories
  can be "flat" (2022-03-02.norg), "nested" (2022/03/02.norg),
  a lua string with the format given to `os.date()` or a lua function
  that returns a lua string with the same format.
  
  </div>
  
  </h6>
  
  ```lua
  "nested"
  ```
  
  </details>

* <details open>
  
  <summary><code>template_name</code> (string)</summary>
  
  <h6>
  
  <div>
  
  The name of the template file
  
  </div>
  
  </h6>
  
  ```lua
  "template.norg"
  ```
  
  </details>

* <details open>
  
  <summary><code>toc_format</code> (nil)</summary>
  
  <h6>
  
  <div>
  
  Formatter function used to generate the toc file
  receives a table that contains tables like { yy, mm, dd, link, title }
  must return a table of strings
  
  </div>
  
  </h6>
  
  ```lua
  nil
  ```
  
  </details>

* <details open>
  
  <summary><code>use_template</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  Use your journal_folder template
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>workspace</code> (nil)</summary>
  
  <h6>
  
  <div>
  
  Which workspace to use for the journal files, default is the current
  
  </div>
  
  </h6>
  
  ```lua
  nil
  ```
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.

