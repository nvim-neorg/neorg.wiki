<div align="center">

# `core.norg.news`

### It's like newspapers about Neorg... but digital!

`core.norg.news` displays information about any breaking changes or important information about the state of Neorg.



</div>

# Overview

When any sort of critical event occurs within Neorg (a big breaking change is pushed or any other form
of noteworthy information) the next version of Neorg will ship with a new news file, which is then displayed
to you, the user.

When a new bit of news is found, Neorg will prompt you with a message telling you which versions have news
that you have not viewed yet. The message will appear when Neovim starts up, and will permanently disappear
once you view (or dismiss) the news.

To view all available news for every version, use `:Neorg news all`. To view only the news you haven't seen
yet, use `:Neorg news new`. Consequently, there is also a `:Neorg news old` command to view only seen news.

To dismiss all news for the current version, use `:Neorg news dismiss`. This will not display the news,
and you may peacefully continue whatever you were doing previously.

# Configuration

* <details open>
  
  <summary><code>check_news</code> (boolean)</summary>
  
  <h6>
  
  <div>
  
  An "enable" switch - when true, will check for new news on startup.
  If false, will not perform any operations.
  
  </div>
  
  </h6>
  
  ```lua
  true
  ```
  
  </details>


# Required Modules

- [`core.neorgcmd`](https://github.com/nvim-neorg/neorg/wiki/Neorgcmd-Module) - This module deals with handling everything related to the `:Neorg` command.
- [`core.storage`](https://github.com/nvim-neorg/neorg/wiki/Storage) - Deals with storing persistent data across Neorg sessions.
- [`core.ui`](https://github.com/nvim-neorg/neorg/wiki/Core-UI) - A set of public functions to help developers create and manage UI (selection popups, prompts...) in their modules.

