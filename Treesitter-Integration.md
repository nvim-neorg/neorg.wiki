# TreeSitter integration in Neorg

## Summary
A module designed to integrate TreeSitter into Neorg.

## Overview

## Usage
### How to Apply
- This module is already present in the [`core.defaults`](https://github.com/nvim-neorg/neorg/wiki/Defaults) metamodule.
  You can load the module with:
  ```lua
  ["core.defaults"] = {},
  ```
  In your Neorg setup.
- To manually load the module, place this code in your Neorg setup:
  ```lua
  ["core.integrations.treesitter"] = {
     config = { -- Note that this table is optional and doesn't need to be provided
         -- Configuration here
     }
  }
  ```
  Consult the [configuration](#Configuration) section to see how you can configure `core.integrations.treesitter` to your liking.

### Configuration
- `highlights`

The TS highlights for each Neorg type

```lua
{
  Tag = {
-- The + tells neorg to link to an existing hl
Begin = "+TSKeyword",

-- Supply any arguments you would to :highlight here
-- Example: ["end"] = "guifg=#93042b",
["End"] = "+TSKeyword",

Name = {
 [""] = "+TSNone",
 Word = "+TSKeyword",
},

Parameter = "+TSType",
  },

  CarryoverTag = {
Begin = "+TSLabel",

Name = {
 [""] = "+TSNone",
 Word = "+TSLabel",
},

Parameter = "+TSString",
  },

  Heading = {
["1"] = {
 Title = "+TSAttribute",
 Prefix = "+TSAttribute",
},
["2"] = {
 Title = "+TSLabel",
 Prefix = "+TSLabel",
},
["3"] = {
 Title = "+TSMath",
 Prefix = "+TSMath",
},
["4"] = {
 Title = "+TSString",
 Prefix = "+TSString",
},
["5"] = {
 Title = "+TSLabel",
 Prefix = "+TSLabel",
},
["6"] = {
 Title = "+TSMath",
 Prefix = "+TSMath",
},
  },

  Error = "+TSError",

  Marker = {
[""] = "+TSLabel",
Title = "+TSNone",
  },

  Definition = {
[""] = "+TSPunctDelimiter",
End = "+TSPunctDelimiter",
Title = "+TSStrong",
Content = "+TSEmphasis",
  },

  Footnote = {
[""] = "+TSPunctDelimiter",
End = "+TSPunctDelimiter",
Title = "+TSStrong",
Content = "+TSEmphasis",
  },

  EscapeSequence = "+TSType",

  TodoItem = {
["1"] = {
 [""] = "+NeorgUnorderedList1",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
["2"] = {
 [""] = "+NeorgUnorderedList2",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
["3"] = {
 [""] = "+NeorgUnorderedList3",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
["4"] = {
 [""] = "+NeorgUnorderedList4",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
["5"] = {
 [""] = "+NeorgUnorderedList5",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
["6"] = {
 [""] = "+NeorgUnorderedList6",

 Undone = "+TSPunctDelimiter",
 Pending = "+TSNamespace",
 Done = "+TSString",
 Cancelled = "+Whitespace",
 Urgent = "+TSDanger",
 OnHold = "+TSNote",
 Recurring = "+TSRepeat",
 Uncertain = "+TSBoolean",
},
  },

  Unordered = {
List = {
 ["1"] = {
  [""] = "+TSPunctDelimiter",
 },
 ["2"] = {
  [""] = "+TSPunctDelimiter",
 },
 ["3"] = {
  [""] = "+TSPunctDelimiter",
 },
 ["4"] = {
  [""] = "+TSPunctDelimiter",
 },
 ["5"] = {
  [""] = "+TSPunctDelimiter",
 },
 ["6"] = {
  [""] = "+TSPunctDelimiter",
 },
},

Link = {
 ["1"] = {
  [""] = "+NeorgUnorderedList1",
 },
 ["2"] = {
  [""] = "+NeorgUnorderedList2",
 },
 ["3"] = {
  [""] = "+NeorgUnorderedList3",
 },
 ["4"] = {
  [""] = "+NeorgUnorderedList4",
 },
 ["5"] = {
  [""] = "+NeorgUnorderedList5",
 },
 ["6"] = {
  [""] = "+NeorgUnorderedList6",
 },
},
  },

  Ordered = {
List = {
 ["1"] = {
  [""] = "+TSRepeat",
 },
 ["2"] = {
  [""] = "+TSRepeat",
 },
 ["3"] = {
  [""] = "+TSRepeat",
 },
 ["4"] = {
  [""] = "+TSRepeat",
 },
 ["5"] = {
  [""] = "+TSRepeat",
 },
 ["6"] = {
  [""] = "+TSRepeat",
 },
},

Link = {
 ["1"] = {
  [""] = "+NeorgOrderedList1",
 },
 ["2"] = {
  [""] = "+NeorgOrderedList2",
 },
 ["3"] = {
  [""] = "+NeorgOrderedList3",
 },
 ["4"] = {
  [""] = "+NeorgOrderedList4",
 },
 ["5"] = {
  [""] = "+NeorgOrderedList5",
 },
 ["6"] = {
  [""] = "+NeorgOrderedList6",
 },
},
  },

  Quote = {
["1"] = {
 [""] = "+TSPunctDelimiter",
 Content = "+TSPunctDelimiter",
},
["2"] = {
 [""] = "+Blue",
 Content = "+Blue",
},
["3"] = {
 [""] = "+Yellow",
 Content = "+Yellow",
},
["4"] = {
 [""] = "+Red",
 Content = "+Red",
},
["5"] = {
 [""] = "+Green",
 Content = "+Green",
},
["6"] = {
 [""] = "+Brown",
 Content = "+Brown",
},
  },

  Anchor = {
Declaration = {
 Delimiter = "+Normal",
 Text = "+TSTextReference",
},
Definition = {
 Delimiter = "+Normal",
},
  },

  Insertion = {
[""] = "cterm=bold gui=bold",
Prefix = "+TSPunctDelimiter",
Variable = {
 [""] = "+TSString",
 Value = "+TSPunctDelimiter",
},
Item = "+TSNamespace",
Parameters = "+TSComment",
  },

  Link = {
Text = {
 [""] = "+TSURI",
 Delimiter = "+Normal",
},

File = {
 [""] = "+TSComment",
 Delimiter = "+Normal",
},

Location = {
 Delimiter = "+Normal",

 URL = "+TSURI",

 Generic = {
  [""] = "+TSType",
  Prefix = "+TSType",
 },

 ExternalFile = {
  [""] = "+TSLabel",
  Prefix = "+TSLabel",
 },

 Marker = {
  [""] = "+NeorgMarkerTitle",
  Prefix = "+NeorgMarker",
 },

 Definition = {
  [""] = "+NeorgDefinitionTitle",
  Prefix = "+NeorgDefinition",
 },

 Footnote = {
  [""] = "+NeorgFootnoteTitle",
  Prefix = "+NeorgFootnote",
 },

 Heading = {
  ["1"] = {
[""] = "+NeorgHeading1Title",
Prefix = "+NeorgHeading1Prefix",
  },

  ["2"] = {
[""] = "+NeorgHeading2Title",
Prefix = "+NeorgHeading2Prefix",
  },

  ["3"] = {
[""] = "+NeorgHeading3Title",
Prefix = "+NeorgHeading3Prefix",
  },

  ["4"] = {
[""] = "+NeorgHeading4Title",
Prefix = "+NeorgHeading4Prefix",
  },

  ["5"] = {
[""] = "+NeorgHeading5Title",
Prefix = "+NeorgHeading5Prefix",
  },

  ["6"] = {
[""] = "+NeorgHeading6Title",
Prefix = "+NeorgHeading6Prefix",
  },
 },
},
  },

  Markup = {
Bold = {
 [""] = "+TSStrong",
 Delimiter = "+NonText",
},
Italic = {
 [""] = "+TSEmphasis",
 Delimiter = "+NonText",
},
Underline = {
 [""] = "+TSUnderline",
 Delimiter = "+NonText",
},
Strikethrough = {
 [""] = "+TSStrike",
 Delimiter = "+NonText",
},
Spoiler = {
 [""] = "+TSDanger",
 Delimiter = "+NonText",
},
Subscript = {
 [""] = "+TSLabel",
 Delimiter = "+NonText",
},
Superscript = {
 [""] = "+TSNumber",
 Delimiter = "+NonText",
},
Math = {
 [""] = "+TSMath",
 Delimiter = "+NonText",
},
Variable = {
 [""] = "+NeorgInsertionVariable",
 Delimiter = "+NonText",
},
Verbatim = {
 Delimiter = "+NonText",
},
InlineComment = {
 Delimiter = "+NonText",
},
  },

  StrongParagraphDelimiter = "+TSPunctDelimiter",
  WeakParagraphDelimiter = "+TSPunctDelimiter",
  HorizontalLine = "+TSPunctDelimiter",

  TrailingModifier = "+TSPunctDelimiter",
  LinkModifier = "+TSPunctDelimiter",

  DocumentMeta = {
Key = "+TSField",
Value = "+TSString",
Carryover = "+TSRepeat",
Title = "+TSTitle",

Object = {
 Bracket = "+TSPunctBracket",
},

Array = {
 Bracket = "+TSPunctBracket",
 Value = "+Normal",
},
  },
}
```
- `dim`

Where and how to dim TS types

```lua
{
  CodeBlock = {
reference = "Normal",
percentage = 15,
affect = "background",
  },
}
```
- `generate_shorthands`

TODO: Document this

```lua
true
```
## Developer Usage
### Public API
This segment will detail all of the functions `core.integrations.treesitter` exposes. All of these functions reside in the `public` table.

- `get_ts_utils`
- `get_node_range`
- `goto_next_heading`
- `tree_map`
- `tree_map_rec`
- `goto_previous_heading`
- `parse_tag`
- `get_all_nodes`
- `get_first_node`
- `get_first_node_recursive`
- `get_node_text`
- `get_tag_info`
- `get_document_root`
- `find_parent`

### Examples
None Provided

## Extra Info
### Version
This module supports at least version **0.0.9**.
The current Neorg version is **0.0.9**.

### Imports
This module does not import any other files.

### Requires
- [`core.highlights`](https://github.com/nvim-neorg/neorg/wiki/Core-Highlights) - Manages your highlight groups with this module.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/Keybinds) - Module for managing keybindings with Neorg mode support.

### Required by
- [`core.norg.completion`](https://github.com/nvim-neorg/neorg/wiki/Completion) - A wrapper to interface with several different completion engines.
- [`core.norg.concealer`](https://github.com/nvim-neorg/neorg/wiki/Concealer) - Enhances the basic Neorg experience by using icons instead of text.
- [`core.norg.esupports`](https://github.com/nvim-neorg/neorg/wiki/Editing-Supports) - Module for supporting the user while editing.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/Qol-Toc) - Generates a Table of Content from the Neorg file.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
- [`core.gtd.queries`](https://github.com/nvim-neorg/neorg/wiki/GTD-Queries) - Gets tasks, projects and useful information for the GTD system.
- [`core.gtd.ui`](https://github.com/nvim-neorg/neorg/wiki/GTD-UI) - Nicely displays GTD related information.
