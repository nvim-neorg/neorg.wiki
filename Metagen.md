<div align="center">

# `core.norg.esupports.metagen`

### Manually Writing Metadata? No Thanks

The metagen module automatically places relevant metadata at the top of your `.norg` files.



</div>

# Overview

The metagen module exposes two commands - `:Neorg inject-metadata` and `:Neorg update-metadata`.

- The `inject-metadata` command will remove any existing metadata and overwrite it with fresh information.
- The `update-metadata` preserves existing info, updating things like the `updated` fields (when the file
  was last edited) as well as a few other non-destructive fields.

# Configuration

* <details open>
  
  <summary><code>delimiter</code> (string)</summary>
  
  <h6>
  
  <div>
  
  Custom delimiter between tag and value
  
  </div>
  
  </h6>
  
  ```lua
  ": "
  ```
  
  </details>

* <details open>
  
  <summary><code>tab</code> (string)</summary>
  
  <h6>
  
  <div>
  
  How to generate a tabulation inside the `@document.meta` tag
  
  </div>
  
  </h6>
  
  ```lua
  ""
  ```
  
  </details>

* <details open>
  
  <summary><code>template</code> (list)</summary>
  
  <h6>
  
  <div>
  
  Custom template to use for generating content inside `@document.meta` tag
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The title field generates a title for the file based on the filename.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "title"
         ```
         
         </details>
       * <details>
         
         <summary> (function)</summary>
         
         <br>
         
         ```lua
         function()
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The description field is always kept empty for the user to fill in.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "description"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         ""
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The authors field is autopopulated by querying the current user's system username.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "authors"
         ```
         
         </details>
       * <details>
         
         <summary> (function)</summary>
         
         <br>
         
         ```lua
         require("neorg.external.helpers").get_username
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The categories field is always kept empty for the user to fill in.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "categories"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         ""
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The created field is populated with the current date as returned by `os.date`.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "created"
         ```
         
         </details>
       * <details>
         
         <summary> (function)</summary>
         
         <br>
         
         ```lua
         function()
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     When creating fresh, new metadata, the updated field is populated the same way
     as the `created` date.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "updated"
         ```
         
         </details>
       * <details>
         
         <summary> (function)</summary>
         
         <br>
         
         ```lua
         function()
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary> (list)</summary>
     
     <h6>
     
     <div>
     
     The version field determines which Norg version was used when
     the file was created.
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         "version"
         ```
         
         </details>
       * <details>
         
         <summary> (string)</summary>
         
         <br>
         
         ```lua
         require("neorg.config").norg_version
         ```
         
         </details>
     
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>type</code> (string)</summary>
  
  <h6>
  
  <div>
  
  One of "none", "auto" or "empty"
  - "none" generates no metadata
  - "auto" generates metadata if it is not present
  - "empty" generates metadata only for new files/buffers.
  
  </div>
  
  </h6>
  
  ```lua
  "none"
  ```
  
  </details>

* <details open>
  
  <summary><code>update_date</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  Whether updated date field should be automatically updated on save if required
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate Treesitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

