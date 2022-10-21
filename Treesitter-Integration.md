# TreeSitter integration in Neorg
A module designed to integrate TreeSitter into Neorg.

## Overview

## Configuration

<dl>
<dt>
configure_parsers
</dt>

<dd>
If true will auto-configure the parsers to use the recommended setup.
Sometimes `nvim-treesitter`'s repositories lag behind and this is the only good fix.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
install_parsers
</dt>

<dd>
If true will automatically install parsers if they are not present.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
parser_configs
</dt>

<dd>
Configurations for each parser as expected by `nvim-treesitter`.
If you want to tweak your parser configs you can do so here.

  Default Value:
  ```lua
  
  ```
</dd>
</dl>

## Keybinds
- [`j`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L77) - Closes the TOC split
- [`k`](https://github.com/nvim-neorg/neorg/blob/main/lua/neorg/modules/core/keybinds/keybinds.lua#L80) - Closes the TOC split

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.integrations.treesitter"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.integrations.treesitter` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.integrations.treesitter` exposes. All of these functions reside in the `public` table.

- `get_ts_utils`
- `get_first_node_recursive`
- `get_first_node`
- `get_node_text`
- `goto_previous_query_match`
- `tree_map_rec`
- `get_tag_info`
- `goto_next_query_match`
- `get_first_node_on_line`
- `get_node_range`
- `find_parent`
- `tree_map`
- `get_document_metadata`
- `get_document_root`
- `get_all_nodes`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.15**.
The current Neorg version is **0.0.15**.

### Imports
This module does not import any other files.

### Requires
- [`core.highlights`](https://github.com/nvim-neorg/neorg/wiki/Core-Highlights) - Manages your highlight groups with this module.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
- [`core.norg.completion`](https://github.com/nvim-neorg/neorg/wiki/Completion) - A wrapper to interface with several different completion engines.
- [`core.norg.concealer`](https://github.com/nvim-neorg/neorg/wiki/Concealer) - Enhances the basic Neorg experience by using icons instead of text.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.indent`](https://github.com/nvim-neorg/neorg/wiki/Indent) - A set of instructions for Neovim to indent Neorg documents.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
- [`core.export`](https://github.com/nvim-neorg/neorg/wiki/Exporting-Files) - Exports Neorg documents into any other supported filetype.
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
- [`core.syntax`](https://github.com/nvim-neorg/neorg/wiki/Syntax) - Handles interaction for syntax files for code blocks.
- [`core.tangle`](https://github.com/nvim-neorg/neorg/wiki/Tangling) - An Advanced Code Block Exporter.
- [`core.export.markdown`](https://github.com/nvim-neorg/neorg/wiki/Markdown-Export) - Interface for `core.export` to allow exporting to markdown.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
