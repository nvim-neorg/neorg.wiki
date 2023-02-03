<div align="center">

# `core.integrations.treesitter`

### TreeSitter integration in Neorg





</div>


# Configuration

* <details open>
  
  <summary><code>configure_parsers</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  If true will auto-configure the parsers to use the recommended setup.
  Sometimes `nvim-treesitter`'s repositories lag behind and this is the only good fix.
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>install_parsers</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  If true will automatically install parsers if they are not present.
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>parser_configs</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Configurations for each parser as expected by `nvim-treesitter`.
  If you want to tweak your parser configs you can do so here.
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>norg</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>branch</code> (string)</summary>
         
         <br>
         
         ```lua
         "main"
         ```
         
         </details>
       * <details>
         
         <summary><code>files</code> (list)</summary>
         
         <br>
         
         
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "src/parser.c"
              ```
              
              </details>
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "src/scanner.cc"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>revision</code> (string)</summary>
         
         <br>
         
         ```lua
         "6348056b999f06c2c7f43bb0a5aa7cfde5302712"
         ```
         
         </details>
       * <details>
         
         <summary><code>url</code> (string)</summary>
         
         <br>
         
         ```lua
         "https://github.com/nvim-neorg/tree-sitter-norg"
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>norg_meta</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>branch</code> (string)</summary>
         
         <br>
         
         ```lua
         "main"
         ```
         
         </details>
       * <details>
         
         <summary><code>files</code> (list)</summary>
         
         <br>
         
         
            * <details>
              
              <summary> (string)</summary>
              
              <br>
              
              ```lua
              "src/parser.c"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>revision</code> (string)</summary>
         
         <br>
         
         ```lua
         "e93dcbc56a472649547cfc288f10ae4a93ef8795"
         ```
         
         </details>
       * <details>
         
         <summary><code>url</code> (string)</summary>
         
         <br>
         
         ```lua
         "https://github.com/nvim-neorg/tree-sitter-norg-meta"
         ```
         
         </details>
     
     
     </details>
  
  
  </details>


# Required Modules

- [`core.highlights`](https://github.com/nvim-neorg/neorg/wiki/Core-Highlights) - Manages your highlight groups with this module.
- [`core.keybinds`](https://github.com/nvim-neorg/neorg/wiki/User-Keybinds) - Module for managing keybindings with Neorg mode support.
- [`core.mode`](https://github.com/nvim-neorg/neorg/wiki/Mode-Manager) - Modes are a way of isolating different parts of Neorg based on the current mode.
- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.

# Required By

- [`core.clipboard`](https://github.com/nvim-neorg/neorg/wiki/Clipboard) - A module to manipulate and interact with the user's clipboard.
- [`core.export`](https://github.com/nvim-neorg/neorg/wiki/Exporting-Files) - Exports Neorg documents into any other supported filetype.
- [`core.export.markdown`](https://github.com/nvim-neorg/neorg/wiki/Markdown-Export) - Interface for `core.export` to allow exporting to markdown.
- [`core.itero`](https://github.com/nvim-neorg/neorg/wiki/Itero) - Module designed to continue lists, headings and other iterables.
- [`core.looking-glass`](https://github.com/nvim-neorg/neorg/wiki/Looking-Glass) - Allows for editing of code blocks within a separate buffer.
- [`core.norg.completion`](https://github.com/nvim-neorg/neorg/wiki/Completion) - A wrapper to interface with several different completion engines.
- [`core.norg.concealer`](https://github.com/nvim-neorg/neorg/wiki/Concealer) - Enhances the basic Neorg experience by using icons instead of text.
- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
- [`core.norg.esupports.indent`](https://github.com/nvim-neorg/neorg/wiki/Indent) - A set of instructions for Neovim to indent Neorg documents.
- [`core.norg.esupports.metagen`](https://github.com/nvim-neorg/neorg/wiki/Metagen) - A Neorg module for generating document metadata automatically.
- [`core.norg.journal`](https://github.com/nvim-neorg/neorg/wiki/Journal) - Easily create files for a journal.
- [`core.norg.manoeuvre`](https://github.com/nvim-neorg/neorg/wiki/Norg-Manoeuvre) - A Neorg module for moving around different elements up and down.
- [`core.norg.qol.toc`](https://github.com/nvim-neorg/neorg/wiki/TOC) - Generates a table of contents for a given Neorg buffer.
- [`core.norg.qol.todo_items`](https://github.com/nvim-neorg/neorg/wiki/Todo-Items) - Module for implementing todo lists.
- [`core.presenter`](https://github.com/nvim-neorg/neorg/wiki/Core-Presenter) - Neorg module to create gorgeous presentation slides.
- [`core.promo`](https://github.com/nvim-neorg/neorg/wiki/Promo) - Promotes or demotes nestable items within Neorg files.
- [`core.queries.native`](https://github.com/nvim-neorg/neorg/wiki/Queries-Module) - TS wrapper in order to fetch nodes using a custom table.
- [`core.syntax`](https://github.com/nvim-neorg/neorg/wiki/Syntax) - Handles interaction for syntax files for code blocks.
- [`core.tangle`](https://github.com/nvim-neorg/neorg/wiki/Tangling) - An Advanced Code Block Exporter.
- [`core.upgrade`](https://github.com/nvim-neorg/neorg/wiki/Upgrade) - Converts old versions of the Norg syntax to newer ones.
