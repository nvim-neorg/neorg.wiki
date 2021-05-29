<div align="center">

# All the keybinds

</div>

This document contains information about all the keybinds that are defined by neorg and which modules
contain them. It will also show code snippets to override those keybinds.

This document will grow as neorg grows. You may want to read [this](https://github.com/vhyrro/neorg/wiki/Keybinds#using-the-prefix-variable) before continuing
in order to get a better grasp of the prefix value in neorg, although that is not necessary.

Defining keybinds may seem very verbose, and that's because it is! We have to make sure that whatever you write will always
yield the same result 100% of the time. There are plans to eventually create a custom `core.user_keybinds` module that will simplify
this process by creating a wrapper around everything, making the process a lot simpler, but it is unavailable for now.

The format for each entry is as follows:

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

# Managing Todo Items
The module that is responsible for managing TODO items is `core.norg.qol.todo_items`.
### Keybinds
`norg`:
- `gtd` - *g t(ask) d(one)*, marks a task as done. *Name: `todo.task_done`*
- `gtu` - *g t(ask) u(ndone)*, marks a task as undone. *Name: `todo.task_undone`*
- `gtp` - *g t(ask) p(ending)*, marks a task as pending. *Name: `todo.task_pending`*

### Configuration
```lua
require('neorg').setup {
	load = {
		["core.defaults"] = {},
		["core.norg.qol.todo_items"] = {
			config = {
				keybinds = {
					norg = {
						["<some_keybind>"] = {
							mode = "n",
							-- Make sure this is the same as one of the names provided above
							name = "todo.task_done"
							opts = { noremap = true, silent = true }
							-- You can read about the prefix value in the hyperlink at the top of the document
							prefix = nil,
						}
					}
				}
			}
		}
	}
}
```
