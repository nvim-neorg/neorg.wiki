<div align="center">

# Welcome to the Neorg wiki!
Want to know how to properly use Neorg? Your answers are contained here.

</div>

# Using Neorg

At first configuring Neorg might be rather scary. I have to define what modules I want to use in the `require('neorg').setup()` function?
I don't even know what the default available values are!
Don't worry, an installation guide is present [here](https://github.com/nvim-neorg/neorg/wiki/Installation), so go ahead and read it!

# Contributing to Neorg

Neorg is a very big and powerful tool behind the scenes - way bigger than it may initially seem.
Modules are its core foundation, and building modules is like building lego bricks to form a massive structure!
There's a whole tutorial dedicated to making modules [right here](https://github.com/nvim-neorg/neorg/wiki/Creating-Modules).
There everything you need will be explained - think of it as a walkthrough.

# Default Modules

Neorg come with some default modules that will be automatically loaded if you require [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) module:

- `core.neorgcmd` - undocumented module
- `core.integrations.treesitter` - undocumented module
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.norg.esupports`](https://github.com/nvim-neorg/neorg/wiki/Editing-Supports) - Module for supporting the user while editing.
- `core.norg.qol.todo_items` - undocumented module
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
- `core.mode` - undocumented module
- `core.keybinds` - undocumented module
- `core.norg.esupports.metagen` - undocumented module
- `core.norg.esupports.hop` - undocumented module
- `core.norg.manoeuvre` - undocumented module

# All Neorg Modules

Neorg comes with its own builtin modules to make development easier. Below is a list of all currently implemented builtin modules:
- `core.gtd.queries.helpers` - undocumented module
- `core.gtd.ui.displayers` - undocumented module
- [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) - Metamodule for storing the most necessary modules.
- `core.neorgcmd` - undocumented module
- `core.integrations.treesitter` - undocumented module
- `core.gtd.queries.modifiers` - undocumented module
- `core.norg.concealer.preset_diamond` - undocumented module
- `core.norg.dirman` - undocumented module
- `core.integrations.nvim-compe` - undocumented module
- [`core.integrations.nvim-cmp`](https://github.com/nvim-neorg/neorg/wiki/Nvim-Cmp) - A module for integrating nvim-cmp with Neorg.
- `core.ui` - undocumented module
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
- `core.norg.completion` - undocumented module
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.storage`](https://github.com/nvim-neorg/neorg/wiki/Storage) - Deals with storing persistent data across Neorg sessions.
- `core.ui.selection_popup` - undocumented module
- `core.norg.concealer.preset_varied` - undocumented module
- `core.norg.concealer` - undocumented module
- `core.neorgcmd.commands.module.load` - undocumented module
- `core.ui.text_popup` - undocumented module
- [`core.norg.esupports`](https://github.com/nvim-neorg/neorg/wiki/Editing-Supports) - Module for supporting the user while editing.
- `core.norg.qol.todo_items` - undocumented module
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.gtd.base`](https://github.com/nvim-neorg/neorg/wiki/Getting-Things-Done) - Manages your tasks with Neorg using the Getting Things Done methodology.
- `core.norg.concealer.preset_basic` - undocumented module
- `core.gtd.ui.views_popup_helpers` - undocumented module
- `core.neorgcmd.commands.return` - undocumented module
- [`core.norg.news`](https://github.com/nvim-neorg/neorg/wiki/Displaying-News) - Handles the displaying of Neorg news and other forms of media in a popup.
- `core.gtd.queries.retrievers` - undocumented module
- `core.scanner` - undocumented module
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- `core.neorgcmd.commands.module.list` - undocumented module
- `core.gtd.queries.creators` - undocumented module
- `core.highlights` - undocumented module
- `core.mode` - undocumented module
- `core.keybinds` - undocumented module
- `core.norg.esupports.metagen` - undocumented module
- `core.norg.esupports.hop` - undocumented module
- `core.norg.manoeuvre` - undocumented module
- `core.gtd.ui.selection_popups` - undocumented module
- `core.keybinds.default_keybinds` - undocumented module
- `core.gtd.ui.edit_popup_helpers` - undocumented module
