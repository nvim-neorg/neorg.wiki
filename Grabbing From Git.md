# Using `core.gitgrabber` to Manage Repositories

`core.gitgrabber` is a module designed to install, update and manage repositories on the user's local filesystem. Here's how it works (assumes you've read [Creating Modules.md](https://github.com/vhyrro/neorg/wiki/Creating-Modules)):

```lua
require('neorg.modules.base')

local module = neorg.modules.create("proof.of.concept")

module.setup = function()
	return { success = true, requires = { "core.gitgrabber" } }
end

module.load = function()
	local gg = module.required["core.gitgrabber"]

	-- Do not do anything to with the repo, simply add it to the list of tracked locations
	gg.track("some/repo", "~/my_location")

	-- If the repo is not already present it gets installed, otherwise it gets updated
	gg.manage("some/repo", "~/my_location")

	-- Goes through each tracked location and invokes the manage() function on it
	gg.update_all()

	-- Mostly an internal function, invokes the git process. Arguments:
	-- split_repo (string[2]) - if the repo we want is i.e. some/repo, then this value should be vim.split("some/repo", "/", true (string) - path to where store the repo)
	-- location (string) - path to where store the repo
	-- args (table) - the table to be passed into the git command via vim.loop.spawn
	-- verification (function(install_location) -> directory (string), error (string)) - function to verify whether the installed repo is valid and meets the requirements. The function returns two values, the directory which should exist in order for the repo to be considered valid and the error message in case the directory doesn't exist.
	gg.invoke_git({ "some", "repo" }, "~/my_location", { "clone", "some/repo", "~/my_location" }, function(install_location)
		return install_location .. "/some_directory", "repo doesn't have the some_directory directory"
	end)
end

return module
```
