<div align="center">

# All the keybinds

</div>

This document contains information about all the keybinds that are mappable by neorg and which modules
contain them. It will also show code snippets to set/override those keybinds.

This document will grow as neorg grows. The format for each entry is as follows:

# A General Description
Information about the module's name and some extra info.

### Keybinds

`<some neorg mode>`:
- `<some keybind>` - \<expanded abbreviation\>, \<description\>
- `<some other keybind>` - \<expanded abbreviation\>, \<description\>

### Configuration
```lua
print("Code snippet explaining the configuration process")
```

---
---

# Table of Contents
- [Managing TODO Items](#managing-todo-items)
- [Keybind Megalist](#keybind-megalist)

# Managing Todo Items
The module that is responsible for managing TODO items is `core.norg.qol.todo_items`.
### Keybinds
`norg`:
- `gtd` - *g t(ask) d(one)*, marks a task as done. *Name: `todo.task_done`*
- `gtu` - *g t(ask) u(ndone)*, marks a task as undone. *Name: `todo.task_undone`*
- `gtp` - *g t(ask) p(ending)*, marks a task as pending. *Name: `todo.task_pending`*
- `gtt` - *g t(ask) t(oggle)*, toggles between all the task states. *Name: `todo.task_cycle`*

### Configuration
```lua
vim.api.nvim_set_keymap("n", "gtd", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_done", { silent = true })
vim.api.nvim_set_keymap("n", "gtu", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_undone", { silent = true })
vim.api.nvim_set_keymap("n", "gtp", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_pending", { silent = true })
vim.api.nvim_set_keymap("n", "gtt", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_cycle", { silent = true })
```

# Keybind Megalist
This is a massive code block that you can easily copy and paste into any configuration and be up and running with all the recommended default keybinds and features that neorg provides:
```lua
-- This sets the leader for all neorg keybinds. It is separate from the regular <Leader>,
-- And allows you to shove every neorg keybind under one "umbrella".
local neorg_leader = "<Leader>" -- You may also want to set this to <Leader>o for "organization"

-- NEORG KEYBINDS

-- Keys for managing TODO items and setting their states
vim.api.nvim_set_keymap("n", "gtd", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_done", { silent = true })
vim.api.nvim_set_keymap("n", "gtu", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_undone", { silent = true })
vim.api.nvim_set_keymap("n", "gtp", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_pending", { silent = true })
vim.api.nvim_set_keymap("n", "gtt", ":Neorg keybind norg core.norg.qol.todo_items.todo.task_cycle", { silent = true })
```
