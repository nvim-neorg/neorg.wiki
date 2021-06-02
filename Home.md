<div align="center">

# Welcome to the neorg wiki!

Want to know how to properly use neorg? Your answers are contained here.

</div>

# DISCLAIMER:
Since neorg doesn't have any end-user functionality yet, a portion of the stuff you read here will be purely theoretical. Please keep that in mind as you read these docs.

---

Table of contents:
- [I want to know how to use neorg](#using-neorg)
- [I want to develop for neorg](#developing-for-neorg)
- [I want to know how to use the inbuilt modules](#builtin-modules)

# Using Neorg
At first configuring neorg might be rather scary. I have to define what modules I want to use in the `require('neorg').setup()` function? I don't even know what the default available values are.

Don't worry, an installation guide is present [here](https://github.com/vhyrro/neorg/wiki/Installation), so go ahead and read it!

# Developing for Neorg
Want to create your own modules? There's a whole tutorial dedicated to that [right here](https://github.com/vhyrro/neorg/wiki/Creating-Modules). There everything you need will be explained - think of it as a walkthrough.

# Builtin Modules
Neorg comes with its own builtin modules to make development easier. Below is a list of all currently implemented builtin modules that are worth mentioning:
- [`core.autocommands`](https://github.com/vhyrro/neorg/wiki/Autocommands) - a module for wrapping events around autocommands
- [`core.keybinds`](https://github.com/vhyrro/neorg/wiki/Keybinds) - a module for binding events to keybinds
- [`core.neorgcmd`](https://github.com/vhyrro/neorg/wiki/Neorg-Command) - a module for interacting with the `:Neorg` command
- [`core.gitgrabber`](https://github.com/vhyrro/neorg/wiki/Grabbing-From-Git) - a module for managing, installing and updating repos
- [`core.module_manager`](https://github.com/vhyrro/neorg/wiki/Managing-Community-Modules) - a module for managing community-made modules. Essentially a wrapper around `core.gitgrabber`
- [`core.norg.concealer`](https://github.com/vhyrro/neorg/wiki/Concealing) - beautifies your text editing experience by using sleek icons in place of certain patterns of text.
