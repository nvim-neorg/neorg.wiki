# The `core.tangle` Module
An Advanced Code Block Exporter.

## Overview
The goal of this module is to allow users to spit out the contents of code blocks into
many different files. This is the primary component required for a literate configuration in Neorg.

## Commands
- `:Neorg tangle current-file` - performs all possible tangling operations on the current file

## Mini-Tutorial
By default, *zero* code blocks are tangled. You must provide where you'd like to tangle each code block manually (we'll get to global configuration later).
To do so, add a `#tangle <output-file>` tag above the code block you'd wish to export. For example:

```norg
#tangle init.lua
https://github.com/nvim-neorg/neorg/wiki/ lua
print("Hello World!")
https://github.com/nvim-neorg/neorg/wiki/
```
The above snippet will *only* tangle that single code block to the desired output file: `init.lua`.

### Global Tangling for Single Files
Apart from tangling a single or a set of code blocks, you can declare a global output file in the document's metadata:
```norg
https://github.com/nvim-neorg/neorg/wiki/
tangle: ./init.lua
https://github.com/nvim-neorg/neorg/wiki/
```

This will tangle all `lua` code blocks to `init.lua`, *unless* the code block has an explicit `#tangle` tag associated with it, in which case
the `#tangle` tag takes precedence.

### Global Tangling for Multiple Files
Apart from a single filepath, you can provide many in an array:
```norg
https://github.com/nvim-neorg/neorg/wiki/
tangle: [
    ./init.lua
    ./output.hs
]
https://github.com/nvim-neorg/neorg/wiki/
```

The above snippet tells the Neorg tangling engine to tangle all `lua` code blocks to `./init.lua` and all `haskell` code blocks to `./output.hs`.
As always if any of the code blocks have a `#tangle` tag then that takes precedence.

### Ignoring Code Blocks
Sometimes when tangling you may want to omit some code blocks. For this you may use the `#tangle.none` tag:
```norg
#tangle.none
https://github.com/nvim-neorg/neorg/wiki/ lua
print("I won't be tangled!")
https://github.com/nvim-neorg/neorg/wiki/
```

### Global Tangling with Extra Options
But wait, it doesn't stop there! You can supply a string to `tangle`, an array to `tangle`, but also an object!
It looks like this:
```norg
https://github.com/nvim-neorg/neorg/wiki/
tangle: {
    languages: {
        lua: ./output.lua
        haskell: my-haskell-file
    }
    scope: all
}
https://github.com/nvim-neorg/neorg/wiki/
```

The `scope` option is discussed in a [later section](#tangling-scopes), what we want to focus on is the `languages` object.
It's a simple language-filepath mapping, but it's especially useful when the output file's language type cannot be inferred from the name.
So far we've been using `init.lua`, `output.hs` - but what if we wanted to export all `haskell` code blocks into `my-file-without-an-extension`?
The only way to do that is through the `languages` object, where we explicitly define the language to tangle. Neat!

### Tangling Scopes
What you've seen so far is the tangler operating in `all` mode. This means it captures all code blocks of a certain type unless that code block is tagged
with `#tangle.none`. There are two other types: `tagged` and `main`.

#### The `tagged` Scope
When in this mode, the tangler will only tangle code blocks that have been `tagged` with a `#tangle` tag.
Note that you don't have to always provide a filetype, and that:
```norg
#tangle
https://github.com/nvim-neorg/neorg/wiki/ lua
https://github.com/nvim-neorg/neorg/wiki/
```
Will use the global output file for that language as defined in the metadata. I.e., if I do:
```norg
https://github.com/nvim-neorg/neorg/wiki/
tangle: {
    languages: {
        lua: ./output.lua
    }
    scope: tagged
}
https://github.com/nvim-neorg/neorg/wiki/

https://github.com/nvim-neorg/neorg/wiki/ lua
print("Hello")
https://github.com/nvim-neorg/neorg/wiki/

#tangle
https://github.com/nvim-neorg/neorg/wiki/ lua
print("Sup")
https://github.com/nvim-neorg/neorg/wiki/

#tangle other-file.lua
https://github.com/nvim-neorg/neorg/wiki/ lua
print("Ayo")
https://github.com/nvim-neorg/neorg/wiki/
```
The first code block will not be touched, the second code block will be tangled to `./output.lua` and the third code block will be tangled to `other-file.lua`. You
can probably see that this system can get expressive pretty quick.

#### The `main` scope
This mode is the opposite of the `tagged` one in that it will only tangle code blocks to files that are defined in the document metadata. I.e. in this case:
```norg
https://github.com/nvim-neorg/neorg/wiki/
tangle: {
    languages: {
        lua: ./output.lua
    }
    scope: main
}
https://github.com/nvim-neorg/neorg/wiki/

https://github.com/nvim-neorg/neorg/wiki/ lua
print("Hello")
https://github.com/nvim-neorg/neorg/wiki/

#tangle
https://github.com/nvim-neorg/neorg/wiki/ lua
print("Sup")
https://github.com/nvim-neorg/neorg/wiki/

#tangle other-file.lua
https://github.com/nvim-neorg/neorg/wiki/ lua
print("Ayo")
https://github.com/nvim-neorg/neorg/wiki/
```
The first code block will be tangled to `./output.lua`, the second code block will also be tangled to `./output.lua` and the third code block will be ignored.

## Configuration
This module exposes no customization options.
## Keybinds
This module defines no keybinds.

## How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.tangle"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.tangle` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.tangle` exposes. All of these functions reside in the `public` table.

- `tangle`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.11**.
The current Neorg version is **0.0.11**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

### Required by
This module isn't required by any other module.
