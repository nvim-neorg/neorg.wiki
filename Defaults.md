# The `core.autocommands` Module
Metamodule for storing the most necessary modules.

## Overview
This file contains all of the most important
modules that any user would want to have a "just works" experience.

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.autocommands"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.autocommands` to your liking.

### Configuration
This module exposes no customization options.
## Developer Usage
### Public API
This segment will detail all of the functions `core.autocommands` exposes. All of these functions reside in the `public` table.

- `enable_autocommand`

### Examples

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
- [`core.highlights`](https://github.com/nvim-neorg/neorg/wiki/Core-Highlights) - Manages your highlight groups with this module.
- [`core.storage`](https://github.com/nvim-neorg/neorg/wiki/Storage) - Deals with storing persistent data across Neorg sessions.
- [`core.syntax`](https://github.com/nvim-neorg/neorg/wiki/Syntax) - Handles interaction for syntax files for code blocks.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.norg.concealer`](https://github.com/nvim-neorg/neorg/wiki/Concealer) - Enhances the basic Neorg experience by using icons instead of text.
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
