If whilst getting started with `lean.nvim` you don't already have a preferred `neovim` configuration, you may find a complete (but minimalistic) example helpful. Below is such an example which should give you enough to get started (or take and modify).

## Install Neovim

Install a recent Neovim (0.12 or newer).

On Linux, if your distribution's package manager ships this version, install it from there.
Otherwise, do so from [the neovim releases page](https://github.com/neovim/neovim/releases).
Ensure if you download it from the releases page that you put it somewhere on your shell's `PATH`, and that it is executable.

On macOS, the best way to do so is instead [via Homebrew](https://brew.sh/), which will definitely give you a new enough version.
After installing Homebrew, in a terminal, run:

```sh
brew install neovim
```

to install the stable version.

## Install Lean

`lean.nvim` does not install Lean itself. Install [Lean's version manager `elan`](https://github.com/leanprover/elan#installation), which will manage installing Lean for you.

## Install and configure `lean.nvim`

Add the following to your `~/.config/nvim/init.lua`:

```lua
vim.pack.add({ "https://github.com/Julian/lean.nvim" })

-- Always show the sign column.
-- The sign column is used to show diagnostics (the E, W, etc. characters
-- on the side) as well as progress indicators while Lean is processing.
-- By default it is only shown when there are signs to display,
-- which causes the buffer contents to shift left and right.
vim.o.signcolumn = "yes:1"

-- Enable lean.nvim, and enable its suggested mappings
require('lean').setup{ mappings = true }

-- Update error messages even while you're typing in insert mode
vim.diagnostic.config{
    underline = true,
    virtual_text = { spacing = 4 },
    update_in_insert = true,
}
```

The plugin will be fetched automatically the next time you start `nvim`.