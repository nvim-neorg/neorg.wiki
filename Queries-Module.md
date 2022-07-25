# Queries Module
TS wrapper in order to fetch nodes using a custom table.

## Overview
This module uses tree-like tables in order to fetch useful informations from a TS tree.

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.queries.native"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.queries.native` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.queries.native` exposes. All of these functions reside in the `public` table.

- `extract_nodes`
- `delete_content`
- `query_from_tree`
- `get_temp_buf`
- `find_parent_node`
- `apply_temp_changes`
- `query_nodes_from_buf`

### Examples
#### Get the content of all todo_item1 in a norg file
```lua
local buf = 1 -- The buffer to query informations

--- https://github.com/nvim-neorg/neorg/wiki/ core.queries.native.tree_node[]
local tree = {
    {
        query = { "first", "document_content" },
        subtree = {
            {
                query = { "all", "generic_list" },
                recursive = true,
                subtree = {
                    {
                        query = { "all", "todo_item1" },
                    },
                },
            },
        },
    },
}

-- Get a list of { node, buf }
local nodes = module.required["core.queries.native"].query_nodes_from_buf(tree, buf)
local extracted_nodes = module.required["core.queries.native"].extract_nodes(nodes)

-- Free the text in memory after reading nodes
module.required["core.queries.native"].delete_content(buf)

print(nodes, extracted_nodes)
```


## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
