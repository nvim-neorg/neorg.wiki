# Base module for Getting Things Done methodology

It's here where the keybinds and commands are created in order to interact with GTD stuff

## Summary

- Call the command `:Neorg gtd views` to nicely show your tasks and projects
- Create a new task with `:Neorg gtd capture`
- Edit the task under the cursor with `:Neorg gtd edit`

## Requires

- `core.norg.dirman`: in order to get full path to the workspace
- `core.keybinds`: (check KEYBINDS for usage)
- `core.gtd.ui`: for gtd UI components
- `core.neorgcmd`: to add commands capabilities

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
### Requires
- `core.norg.dirman` - undocumented module
- `core.keybinds` - undocumented module
- `core.gtd.ui` - undocumented module
- `core.neorgcmd` - undocumented module
