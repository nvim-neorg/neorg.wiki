<div align="center">

# `core.norg.esupports.indent`

### Proper Indents with `core.norg.esupports.indent`





</div>


# Configuration

* <details open>
  
  <summary><code>format_on_enter</code> (boolean)</summary>
  
  <br>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>format_on_escape</code> (boolean)</summary>
  
  <br>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>indents</code> (table)</summary>
  
  <br>
  
  
   * <details>
     
     <summary><code>_</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
       * <details>
         
         <summary><code>modifiers</code> (list)</summary>
         
         <br>
         
         
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "under-headings"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading1</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading2</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading3</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading4</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading5</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading6</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>paragraph_segment</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
       * <details>
         
         <summary><code>modifiers</code> (list)</summary>
         
         <br>
         
         
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "under-headings"
              ```
              
              </details>
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "under-nestable-detached-modifiers"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>ranged_tag</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
       * <details>
         
         <summary><code>modifiers</code> (list)</summary>
         
         <br>
         
         
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "under-headings"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>ranged_tag_content</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (number)</summary>
         
         <br>
         
         ```lua
         -1
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>ranged_tag_end</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (function)</summary>
         
         <br>
         
         ```lua
         function(_, node)
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>strong_paragraph_delimiter</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>indent</code> (function)</summary>
         
         <br>
         
         ```lua
         function(buf, _, line)
         ```
         
         </details>
     
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>modifiers</code> (table)</summary>
  
  <br>
  
  
   * <details>
     
     <summary><code>under-headings</code> (function)</summary>
     
     <h6>
     
     <div>
     
     For any object that can exist under headings
     
     </div>
     
     </h6>
     
     ```lua
     function(_, node)
     ```
     
     </details>
   * <details>
     
     <summary><code>under-nestable-detached-modifiers</code> (function)</summary>
     
     <h6>
     
     <div>
     
     For any object that should be indented under a list
     
     </div>
     
     </h6>
     
     ```lua
     function(_, node)
     ```
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>tweaks</code> (empty list)</summary>
  
  <br>
  
  
  
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

