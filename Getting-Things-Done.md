# Base module for the Getting Things Done methodology

## Summary
Manages your tasks with Neorg using the Getting Things Done methodology.

## Overview
It's here where the keybinds and commands are created in order to interact with GTD stuff

- Call the command `:Neorg gtd views` to nicely show your tasks and projects
- Create a new task with `:Neorg gtd capture`
- Edit the task under the cursor with `:Neorg gtd edit`

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.gtd.base"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](###Configuration) section to see how you can configure `core.gtd.base` to your liking.

## Developer Usage
### Examples
None Provided

## Extra Info
### Version
The `core.gtd.base` module is currently at version **0.1**.

For reference the current Neorg version is **0.1**.

### Requires
- `core.norg.dirman` - undocumented module
- `core.keybinds` - undocumented module
- `core.gtd.ui` - undocumented module
- `core.neorgcmd` - undocumented module
