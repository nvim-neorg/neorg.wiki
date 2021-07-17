# API Calls for `core.highlights`

`core.highlights` is a module designed to manage, well, highlights. It has a few public API functions that you may be interested in:

- `trigger_highlights()` - goes through the publicly defined table of highlights and applies every highlight (i.e. creating them and linking them)
- `clear_highlights()` - completely clears all currently applied highlights
- `add_highlights(highlights)` - takes in a table of highlights and merges it into the main highlight table. Also invokes `trigger_highlights()` to apply them

Don't want API calls but want an explanation of the module? Check [here](https://github.com/vhyrro/neorg/wiki/Custom-Highlights).
