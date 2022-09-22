# Neorg's Markdown Exporter
Interface for `core.export` to allow exporting to markdown.

## Overview
This module exists as an interface for `core.export` to export `.norg` files to MD.
As a user the only reason you would ever have to touch this module is to configure *how* you'd
like your markdown to be exported (i.e. do you want to support certain extensions during the export).

## Configuration

<dl>
<dt>
extensions
</dt>

<dd>
Any extensions you may want to use when exporting to markdown. By
default no extensions are loaded (the exporter is commonmark compliant).
You can also set this value to `"all"` to enable all extensions.
The full extension list is: `todo-items-basic`, `todo-items-pending`, `todo-items-extended`,
`definition-lists`, `mathematics` and 'metadata'.

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
mathematics
</dt>

<dd>
Data about how to render mathematics.
The default is recommended as it is the most common, although certain flavours
of markdown use different syntax.

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
metadata
</dt>

<dd>
Data about how to render metadata
There are a few ways to render metadata blocks, but this is the most
common.

  Default Value:
  ```lua
  
  ```
</dd>
</dl>


<dl>
<dt>
extension
</dt>

<dd>
Used by the exporter to know what extension to use
when creating markdown files.
The default is recommended, although you can change it.

  Default value: `"md"`
</dd>
</dl>

## Keybinds
This module defines no keybinds.

## How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.export.markdown"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.export.markdown` to your liking.

---

# Technical Information
## Developer Usage
### Public API
This segment will detail all of the functions `core.export.markdown` exposes. All of these functions reside in the `public` table.

No public functions exposed.

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.14**.
The current Neorg version is **0.0.14**.

### Imports
This module does not import any other files.

### Requires
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

### Required by
This module isn't required by any other module.
