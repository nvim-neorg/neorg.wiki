# Base module for GTD workflow

## Summary
Manages your tasks with Neorg using the Getting Things Done methodology.

## Overview
GTD ("Getting Things Done") is a system designed to make collecting and executing ideas simple.
You can read more about the GTD implementation [here](https://www.ionos.com/startupguide/productivity/getting-things-done-gtd)!

> Want to use a tutorial project to know the basics of GTD in Neorg ?
> Follow the steps in [this](https://github.com/nvim-neorg/example_workspaces#neorg-gtd-tutorial) repository

It's here where the keybinds and commands are created in order to interact with GTD stuff

- Call the command `:Neorg gtd views` to nicely show your tasks and projects
- Create a new task with `:Neorg gtd capture`
- Edit the task under the cursor with `:Neorg gtd edit`

Note: If you want to open your GTD views without changing your `pwd`, you can open Neorg in silent mode beforehand:

- `:NeorgStart silent=true`
- `:Neorg gtd views`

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
  Consult the [configuration](#Configuration) section to see how you can configure `core.gtd.base` to your liking.

### Configuration
- `workspace`

*Required*: Workspace name to use for gtd related lists

```lua
nil
```
- `exclude`

You can exclude files or directories from gtd parsing by passing them here (relative file path from workspace root)

```lua
{}
```
- `default_lists`

Default lists used for GTD

```lua
{
inbox = "inbox.norg",
},
```
- `syntax`

The syntax to use for gtd.

```lua
{
context = "#contexts",
start = "#time.start",
due = "#time.due",
waiting = "#waiting.for",
},
```
- `displayers`

User configurations for GTD views

```lua
{
projects = {
show_completed_projects = true,
show_projects_without_tasks = true,
},
},
```
- `custom_tag_completion`

Generates custom completion for tags: #contexts,#waiting.for

Generates it only once, when booting Neorg.

It gets all tasks and projects, and retrieve all user-created tag values

```lua
false
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.gtd.base` exposes. All of these functions reside in the `public` table.

No public functions exposed.

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.8**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman) - This module is be responsible for managing directories full of .norg files.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- [`core.gtd.helpers`](https://github.com/nvim-neorg/neorg/wiki/GTD-helpers) - Nice helpers for GTD modules.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.norg.completion`](https://github.com/nvim-neorg/neorg/wiki/Completion) - A wrapper to interface with several different completion engines.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.

### Required by
This module isn't required by any other module.
