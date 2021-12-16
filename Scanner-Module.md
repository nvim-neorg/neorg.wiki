# Scanner module for Neorg.

## Summary
This module is an implementation of a scanner that can be used anywhere TS can't be used.

## Overview
    File: Scanner-Module
    Title: Scanner module for Neorg.
	Summary: This module is an implementation of a scanner that can be used anywhere TS can't be used.

## Usage
### How to Apply
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.scanner"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.scanner` to your liking.

### Configuration
No configuration provided
## Developer Usage
### Public API
This segment will detail all of the functions `core.scanner` exposes. All of these functions reside in the `public` table.

- `current`
- `initialize_new`
- `end_session`
- `lookahead`
- `lookbehind`
- `backtrack`
- `advance`
- `skip`
- `mark_end`
- `halt`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
This module does not require any other modules to operate.

### Required by
- [`core.norg.esupports`](https://github.com/nvim-neorg/neorg/wiki/Editing-Supports) - Module for supporting the user while editing.
