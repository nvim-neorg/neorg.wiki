<div align="center">

# `core.summary`

### Write notes, not boilerplate.

The summary module creates links and annotations to all files in a given workspace.



</div>

# Overview

<!-- TODO: GIF -->
The `core.summary` module exposes a single command - `:Neorg generate-workspace-summary`.

When executed with the cursor hovering over a heading, `core.summary` will generate, you guessed it,
a summary of the entire workspace, with links to each respective entry in that workspace.

The way the summary is generated relies on the `strategy` configuration option, which by default
consults the document metadata (see also [`core.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen))
of each file to build up a tree of categories, titles and descriptions.

# Configuration

* <details open>
  
  <summary><code>strategy</code> (string)</summary>
  
  <h6>
  
  <div>
  
  The strategy to use to generate a summary.
  
  Possible options are:
  - "metadata" - read the metadata to categorize and annotate files. Files
  without metadata will be ignored.
  - "headings" (UNIMPLEMENTED) - read the top level heading and use that as the title.
  files in subdirectories are treated as subheadings.
  @type string|fun(files: string[], heading_level: number?): string[]?
  
  </div>
  
  </h6>
  
  ```lua
  "metadata"
  ```
  
  </details>


# Required Modules

- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

