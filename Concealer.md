<div align="center">

# `core.norg.concealer`

### Concealer Module for Neorg





</div>

# Overview

This module handles the iconification and concealing of several different
syntax elements in your document.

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

# Configuration

* <details open>
  
  <summary><code>dim_code_blocks</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Options related to dimming code block backgrounds
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>adaptive</code> (boolean)</summary>
     
     <h6>
     
     <div>
     
     Will adapt based on the `conceallevel` option.
     If `conceallevel` > 0, then only the content will be dimmed,
     else the whole code block will be dimmed.
     
     </div>
     
     </h6>
     
     ```lua
     true
     ```
     
     </details>
   * <details>
     
     <summary><code>conceal</code> (boolean)</summary>
     
     <h6>
     
     <div>
     
     If `true` will conceal the `@code` and `@end` portion of the code
     block.
     
     </div>
     
     </h6>
     
     ```lua
     true
     ```
     
     </details>
   * <details>
     
     <summary><code>content_only</code> (boolean)</summary>
     
     <h6>
     
     <div>
     
     If true will only dim the content of the code block,
     not the code block itself.
     
     </div>
     
     </h6>
     
     ```lua
     true
     ```
     
     </details>
   * <details>
     
     <summary><code>enabled</code> (boolean)</summary>
     
     <h6>
     
     <div>
     
     Whether you want to dim code blocks
     
     </div>
     
     </h6>
     
     ```lua
     true
     ```
     
     </details>
   * <details>
     
     <summary><code>padding</code> (table)</summary>
     
     <h6>
     
     <div>
     
     Additional padding to apply to either the left or the right.
     Making these values negative is undefined behaviour (it may work, but
     it's not officially supported).
     
     </div>
     
     </h6>
     
     
       * <details>
         
         <summary><code>left</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
       * <details>
         
         <summary><code>right</code> (number)</summary>
         
         <br>
         
         ```lua
         0
         ```
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>width</code> (string)</summary>
     
     <h6>
     
     <div>
     
     The width to use for code block backgrounds.
     
     When set to `fullwidth` (the default), will create a background
     that spans the width of the buffer.
     
     When set to `content`, will only span as far as the longest line
     within the code block.
     
     </div>
     
     </h6>
     
     ```lua
     "fullwidth"
     ```
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>folds</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  If true, Neorg will enable folding by default for `.norg` documents.
  You may use the inbuilt Neovim folding options like `foldnestmax`,
  `foldlevelstart` and others to then tune the behaviour to your liking.
  
  Set to `false` if you do not want Neorg setting anything.
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>

* <details open>
  
  <summary><code>icon_preset</code> (string)</summary>
  
  <h6>
  
  <div>
  
  Which icon preset to use
  Go to [imports](#imports) to see which ones are currently defined
  E.g `core.norg.concealer.preset_diamond` will be `preset = "diamond"`
  
  </div>
  
  </h6>
  
  ```lua
  "basic"
  ```
  
  </details>

* <details open>
  
  <summary><code>icons</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Configuration for icons: their looks and behaviours are contained here
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>definition</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>multi_prefix</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⋙ "
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(multi_definition_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>multi_suffix</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⋘ "
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(multi_definition_suffix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>single</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "≡"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (single_definition_prefix) (link_target_definition) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>delimiter</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>horizontal_line</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.delimiters.horizontal_line"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "─"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(horizontal_line) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>strong</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.delimiters.strong"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⟪"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(strong_paragraph_delimiter) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, text)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>weak</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.delimiters.weak"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⟨"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(weak_paragraph_delimiter) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, text)
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>footnote</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>multi_prefix</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⁑ "
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(multi_footnote_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>multi_suffix</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⁑ "
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(multi_footnote_suffix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>single</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⁎"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (single_footnote_prefix) (link_target_footnote) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>heading</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>level_1</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.1.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "◉"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading1_prefix) (link_target_heading1) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_2</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.2.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              " ◎"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading2_prefix) (link_target_heading2) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_3</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.3.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "  ○"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading3_prefix) (link_target_heading3) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_4</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.4.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "   ✺"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading4_prefix) (link_target_heading4) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_5</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.5.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "    ▶"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading5_prefix) (link_target_heading5) @no-conceal ] @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_6</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.headings.6.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "     ⤷"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "[ (heading6_prefix) (link_target_heading6) @no-conceal ] @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, text)
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>list</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>level_1</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "•"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list1_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_2</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              " •"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list2_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_3</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "  •"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list3_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_4</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "   •"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list4_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_5</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "    •"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list5_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_6</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "     •"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(unordered_list6_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>markup</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>spoiler</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.markup.spoiler"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "•"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(spoiler ("_open") _ @icon ("_close"))"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, text)
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>ordered</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         require("neorg.external.helpers").is_minimum_version(0, 6, 0)
         ```
         
         </details>
       * <details>
         
         <summary><code>level_1</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.punctuation.unicode_dot(                     module.public.concealing.ordered.enumerator.numeric                 )
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list1_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_2</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.enumerator.latin_uppercase
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list2_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_3</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.enumerator.latin_lowercase
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list3_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_4</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.punctuation.unicode_double_parenthesis(                     module.public.concealing.ordered.enumerator.numeric                 )
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list4_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_5</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.enumerator.latin_uppercase
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list5_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_6</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (function)</summary>
              
              <br>
              
              ```lua
              module.public.concealing.ordered.punctuation.unicode_double_parenthesis(                     module.public.concealing.ordered.enumerator.latin_lowercase                 )
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(ordered_list6_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self, _, node)
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>quote</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>level_1</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.1.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote1_prefix) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_2</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.2.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote2_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_3</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.3.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote3_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_4</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.4.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote4_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_5</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.5.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote5_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self)
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>level_6</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>highlight</code> (string)</summary>
              
              <br>
              
              ```lua
              "@neorg.quotes.6.prefix"
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "│"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(quote6_prefix) @icon"
              ```
              
              </details>
            * <details>
              
              <summary><code>render</code> (function)</summary>
              
              <br>
              
              ```lua
              function(self)
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
   * <details>
     
     <summary><code>todo</code> (table)</summary>
     
     <br>
     
     
       * <details>
         
         <summary><code>cancelled</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              ""
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_cancelled) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>done</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              ""
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_done) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>enabled</code> (boolean)</summary>
         
         <br>
         
         ```lua
         true
         ```
         
         </details>
       * <details>
         
         <summary><code>on_hold</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              ""
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_on_hold) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>pending</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              ""
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_pending) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>recurring</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "↺"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_recurring) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>uncertain</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              ""
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_uncertain) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>undone</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "×"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_undone) @icon"
              ```
              
              </details>
         
         
         </details>
       * <details>
         
         <summary><code>urgent</code> (table)</summary>
         
         <br>
         
         
            * <details>
              
              <summary><code>enabled</code> (boolean)</summary>
              
              <br>
              
              ```lua
              true
              ```
              
              </details>
            * <details>
              
              <summary><code>icon</code> (string)</summary>
              
              <br>
              
              ```lua
              "⚠"
              ```
              
              </details>
            * <details>
              
              <summary><code>query</code> (string)</summary>
              
              <br>
              
              ```lua
              "(todo_item_urgent) @icon"
              ```
              
              </details>
         
         
         </details>
     
     
     </details>
  
  
  </details>

* <details open>
  
  <summary><code>performance</code> (table)</summary>
  
  <h6>
  
  <div>
  
  Options related to concealer performance.
  These options are put into effect when the concealer
  has to deal with very large files.
  
  </div>
  
  </h6>
  
  
   * <details>
     
     <summary><code>increment</code> (number)</summary>
     
     <br>
     
     ```lua
     1250
     ```
     
     </details>
   * <details>
     
     <summary><code>interval</code> (number)</summary>
     
     <br>
     
     ```lua
     500
     ```
     
     </details>
   * <details>
     
     <summary><code>max_debounce</code> (number)</summary>
     
     <br>
     
     ```lua
     5
     ```
     
     </details>
   * <details>
     
     <summary><code>timeout</code> (number)</summary>
     
     <br>
     
     ```lua
     0
     ```
     
     </details>
  
  
  </details>


# Required Modules

- [`core.autocommands`](https://github.com/nvim-neorg/neorg/wiki/Autocommands) - Handles the creation and management of Neovim's autocommands.
- [`core.integrations.treesitter`](https://github.com/nvim-neorg/neorg/wiki/Treesitter-Integration) - A module designed to integrate TreeSitter into Neorg.

