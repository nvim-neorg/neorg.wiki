<div align="center">

# `core.norg.esupports.metagen`

### Generate Neorg metadata





</div>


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
     
     <br>
     
     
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
     
     <br>
     
     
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
     
     <br>
     
     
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
     
     <br>
     
     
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
     
     <br>
     
     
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
     
     <br>
     
     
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
     
     <br>
     
     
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
         require("neorg.config").version
         ```
         
         </details>
     
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>type</code> (string)</summary>
  
  <h6>
  
  <div>
  
  One of "none", "auto" or "empty"
  - None generates no metadata
  - Auto generates metadata if it is not present
  - Empty generates metadata only for new files/buffers.
  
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
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.

