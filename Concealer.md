# Concealer Module for Neorg
Enhances the basic Neorg experience by using icons instead of text.

## Overview
This module handles the iconification and concealing of several different
syntax elements in your document.

It's also directly responsible for displaying completion levels
in situations like this:
```norg
* Do Some Things
- ( ) Thing A
- ( ) Thing B
```

Where it will display this instead:
```norg
* Do Some Things (0 of 2) [0% complete]
- ( ) Thing A
- ( ) Thing B
```

Once anticonceal (https://github.com/neovim/neovim/pull/9496) is
a thing, punctuation can be added (without removing the whitespace
between the icon and actual text) like so:

```lua
icon = module.private.ordered_concealing.punctuation.dot(
    module.private.ordered_concealing.icon_renderer.numeric
)
```

Note: this will produce icons like `1.`, `2.`, etc.

You can even chain multiple punctuation wrappers like so:

```lua
icon = module.private.ordered_concealing.punctuation.parenthesis(
    module.private.ordered_concealing.punctuation.dot(
        module.private.ordered_concealing.icon_renderer.numeric
    )
)
```

Note: this will produce icons like `1.)`, `2.)`, etc.

## Configuration

<dl>
<dt>
icon_preset
</dt>

<dd>
Which icon preset to use
Go to [imports](#imports) to see which ones are currently defined
E.g `core.norg.concealer.preset_diamond` will be `preset = "diamond"`

  Default value: `"basic"`
</dd>
</dl>


<dl>
<dt>
icons
</dt>

<dd>
Configuration for icons: their looks and behaviours are contained here

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
dim_code_blocks
</dt>

<dd>
Options related to dimming code block backgrounds

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
enabled
</dt>

<dd>
Whether you want to dim code blocks

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
content_only
</dt>

<dd>
If true will only dim the content of the code block,
not the code block itself.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
adaptive
</dt>

<dd>
Will adapt based on the `conceallevel` option.
If `conceallevel` > 0, then only the content will be dimmed,
else the whole code block will be dimmed.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
width
</dt>

<dd>
The width to use for code block backgrounds.

When set to `fullwidth` (the default), will create a background
that spans the width of the buffer.

When set to `content`, will only span as far as the longest line
within the code block.

  Default value: `"fullwidth"`
</dd>
</dl>


<dl>
<dt>
padding
</dt>

<dd>
Additional padding to apply to either the left or the right.
Making these values negative is undefined behaviour (it may work, but
it's not officially supported).

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
conceal
</dt>

<dd>
If `true` will conceal the `@code` and `@end` portion of the code
block.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
folds
</dt>

<dd>
If true, Neorg will enable folding by default for `.norg` documents.
You may use the inbuilt Neovim folding options like `foldnestmax`,
`foldlevelstart` and others to then tune the behaviour to your liking.

Set to `false` if you do not want Neorg setting anything.

  Default value: `true`
</dd>
</dl>


<dl>
<dt>
performance
</dt>

<dd>
Options related to concealer performance.
These options are put into effect when the concealer
has to deal with very large files.

  Default Value:
  ```lua
  
  ```
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.norg.concealer"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.norg.concealer` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.norg.concealer` exposes. All of these functions reside in the `public` table.

- `trigger_code_block_highlights`
- `toggle_concealer`
- `trigger_icons`
- `get_old_extmarks`
- `foldtext`
- `_set_extmark`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **1.0.0**.
The current Neorg version is **1.0.0**.

### Imports
- [`core.norg.concealer.preset_basic`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/norg/concealer/preset_basic.lua)
- [`core.norg.concealer.preset_varied`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/norg/concealer/preset_varied.lua)
- [`core.norg.concealer.preset_diamond`](https://github.com/nvim-neorg/neorg/tree/main/lua/neorg/modules/core/norg/concealer/preset_diamond.lua)

### Requires
- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
