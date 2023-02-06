<div align="center">

# `core.norg.dirman.utils`

### 





</div>

# Overview

This internal submodule implements some basic utility functions for [`core.norg.dirman`](https://github.com/nvim-neorg/neorg/wiki/Dirman).
Currently the only exposed API function is `expand_path`, which takes a path like `$name/my/location` and
converts `$name` into the full path of the workspace called `name`.

# Configuration

This module provides no configuration options!


# Required By

- [`core.norg.esupports.hop`](https://github.com/nvim-neorg/neorg/wiki/Esupports-Hop) - "Hop" between Neorg links, following them with a single keypress.
