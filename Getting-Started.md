# Getting Started From the Ground Up

If whilst getting started with `lean.nvim` you don't already have a preferred `neovim` setup that includes things like (auto)completion and language server interaction, you may find a complete (but minimalistic) example helpful. Below is such an example which should give you enough to get started (or take and modify).

## Install `neovim`

Install a recent neovim (one newer than 0.5.1, or a nightly).

On Linux, do so from [the neovim releases page](https://github.com/neovim/neovim/releases).
Ensure you put it somewhere on your shell's `PATH`, and that it is executable.

On macOS, the best way to do so is instead [via Homebrew](https://brew.sh/). Once you have it installed, run:

```
brew install --HEAD neovim
```

to install the latest version.

## Install `lean-language-server` (only required for Lean 3)

Install `node` and `npm` from your operating system's package manager, and use `npm` to install `lean-language-server` by running:

```sh
npm install -g lean-language-server
```

to do so globally.

## Install `lean.nvim` and its dependencies

If you do not already use a plugin manager for `neovim`, download [vim-plug following its installation instructions](https://github.com/junegunn/vim-plug#neovim).

Then add:

```vim
Plug 'Julian/lean.nvim'
Plug 'neovim/nvim-lspconfig'
Plug 'nvim-lua/plenary.nvim'
Plug 'hrsh7th/nvim-compe'
```

to your `~/.config/nvim/init.vim` following the [vim-plug example](https://github.com/junegunn/vim-plug#example).

### For packer.nvim

TODO

### For Pathogen

If you use [pathogen](https://github.com/tpope/vim-pathogen) as your plugin manager, run:

```sh
# your pathogen bundle directory
cd $HOME/.config/nvim/bundle/
git clone https://github.com/hrsh7th/nvim-compe.git
git clone https://github.com/nvim-lua/plenary.nvim.git
git clone https://github.com/neovim/nvim-lspconfig.git
git clone https://github.com/Julian/lean.nvim.git
```

## Configuration Files

Create a new file, `~/.config/neovim/ftplugin/lean.lua`, whose contents are:

```lua
-- Required for nvim-compe to work.
-- Note that nvim-compe is deprecated and replaced by a newer plugin
-- https://github.com/hrsh7th/nvim-compe#warning
-- For the minute, it will still work fine, but in the future this
-- example will be updated to show how to use the replacement plugin.
vim.opt.completeopt = { 'menuone', 'noselect' }

-- Always show sign column.
-- The sign column is used by the LSP support to show diagnostics
-- (the E, W, etc. characters on the side)
-- as well as by the Lean plugin to show the orange bars.
-- By default the sign column is only shown if there are signs to show,
-- which means the buffer will constantly jump right and left.
vim.opt.signcolumn = "yes:1"

-- Enable nvim-compe, with 3 completion sources, including LSP
require'compe'.setup{
  autocomplete = false,
  source = {
    nvim_lsp = { priority = 99 },
    nvim_lua = { priority = 99 },
    path = { priority = 99 },
  }
}
-- If you wish to use Tab to complete, include here the code found at:
-- https://github.com/hrsh7th/nvim-compe#how-to-use-tab-to-navigate-completion-menu

-- Configure the language server:

-- You may want to reference the nvim-lspconfig documentation, found at:
-- https://github.com/neovim/nvim-lspconfig#keybindings-and-completion
-- The below is just a simple initial set of mappings which will be bound
-- within Lean files.
local function on_attach(_, bufnr)
    local function buf_set_option(...) vim.api.nvim_buf_set_option(bufnr, ...) end
    local function cmd(mode, key, cmd)
      vim.api.nvim_buf_set_keymap(
        bufnr,
        mode,
        key,
        '<cmd>lua ' .. cmd .. '<CR>',
        {noremap = true}
      )
    end

    -- Autocomplete using the Lean language server
    buf_set_option('omnifunc', 'v:lua.vim.lsp.omnifunc')

    -- gd in normal mode will jump to definition
    cmd('n', 'gd', 'vim.lsp.buf.definition()')
    -- K in normal mode will show the definition of what's under the cursor
    cmd('n', 'K', 'vim.lsp.buf.hover()')

    -- <leader>n will jump to the next Lean line with a diagnostic message on it
    -- <leader>N will jump backwards
    cmd('n', '<leader>n', 'vim.lsp.diagnostic.goto_next{popup_opts = {show_header = false}}')
    cmd('n', '<leader>N', 'vim.lsp.diagnostic.goto_prev{popup_opts = {show_header = false}}')

    -- <leader>K will show all diagnostics for the current line in a popup window
    cmd('n', '<leader>K', 'vim.lsp.diagnostic.show_line_diagnostics{show_header = false}')

    -- <leader>q will load all errors in the current lean file into the location list
    -- (and then will open the location list)
    -- see :h location-list if you don't generally use it in other vim contexts
    cmd('n', '<leader>q', 'vim.lsp.diagnostic.set_loclist()')
end

-- Enable lean.nvim, and enable abbreviations and mappings
require('lean').setup{
    abbreviations = { builtin = true },
    lsp = { on_attach = on_attach },
    lsp3 = { on_attach = on_attach },
    mappings = true,
}

-- Update error messages even while you're typing in insert mode
vim.lsp.handlers["textDocument/publishDiagnostics"] = vim.lsp.with(
  vim.lsp.diagnostic.on_publish_diagnostics, {
    underline = true,
    virtual_text = { spacing = 4 },
    update_in_insert = true,
  }
)
```

<!--
Create a second file, `~/.config/nvim/after/ftplugin/lean3.lua` containing specific settings
for Lean files. You may for instance want to set:

```
-- Always show the orange bars column for progress
vim.opt_local.signcolumn = "yes"
```
-->

## Further Resources

* [defaults.nvim](https://github.com/mjlbach/defaults.nvim) which contains a further starting point for a neovim configuration