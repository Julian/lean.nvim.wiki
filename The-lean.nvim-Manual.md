`lean.nvim`'s goal is to provide a full-featured experience using Lean and to enable combining this experience with the wider ecosystem of Neovim plugins.
Many of us already use Neovim across other programming languages, and hope to carry over what we are familiar with when using Lean.

Inspired somewhat by the [VSCode Manual](https://raw.githubusercontent.com/leanprover/vscode-lean4/master/vscode-lean4/manual/manual.md), this page documents how to use `lean.nvim`.
In doing so it is somewhat prescriptive in how you use the plugin; if you are an experienced (Neo)vim user with strong personal preferences, you certainly can ignore sections below, but if you aren't, you might find what's here useful regardless of whether it is Lean-specific or not.
Please feel free to send feedback or additional questions if there's something you had hoped would be answered here, or to simply edit the page!

# Installation

## Neovim

Neovim is available for every major operating system.
You should install it via your package manager, unless it provides only an out of date version.
If that is the case, you can find binaries provided on the [Neovim releases page](https://github.com/neovim/neovim/releases/) which should work for you.
See also [Neovim's own short installation documentation](https://github.com/neovim/neovim/?tab=readme-ov-file#install-from-package).

## Lean

`lean.nvim` does not currently assist in installing Lean itself.

You should proceed with installing [Lean's version manager `elan`](https://github.com/leanprover/elan?tab=readme-ov-file#installation) or proceed with installation via [the community-built installation script for your operating system](https://leanprover-community.github.io/get_started.html).

## `lean.nvim` (+ Plugin Managers)

There are a number of plugin managers for Neovim whose purpose is to make it easier to install third party plugins for the editor.
Every few years someone invents a new one, and many people move over to it.
Neovim even ships with a [small internal one](https://neovim.io/doc/user/repeat.html#packages) which is based on the venerable [pathogen.vim](https://github.com/tpope/vim-pathogen).
Subjectively, most users still use some plugin manager beyond `:packadd`, with the most popular currently seemingly being [lazy.nvim](https://github.com/folke/lazy.nvim).
Other examples are [pckr.nvim](https://github.com/lewis6991/pckr.nvim) or [vim-plug](https://github.com/junegunn/vim-plug).

In general, `lean.nvim` should work with any of the above, as after all any plugin manager ultimately works by modifying the [`runtimepath`](https://neovim.io/doc/user/options.html#'runtimepath') within Neovim in essentially similar ways.

If you have no preference, [`lazy.nvim`](https://github.com/folke/lazy.nvim) is well designed, fast, reasonably simple to configure, well documented and has a responsive maintainer.
It's what I (@Julian) currently use.

## Distributions of Neovim

Separate from a plugin manager is a *distribution* of Neovim, which will typically package up some opinionated way of laying out configuration along with tweaks to the editor defaults and most often a recommended set of third party plugins.

Here, there are two philosophies. Using a distribution (of neovim or any piece of complex software) is attractive to those getting started because they get you up and running quickly, because they generally save upfront time in figuring out the basics of a configuration layout, and because they often come with lots of additional functionality which you would anyways be looking for.

The *dis*advantage is that distributions often contain lots of things you *won't* use, and worse, make debugging much harder as they change default behavior in a way that often leads to "how do I make Neovim stop doing XYZ" when in fact Neovim does not do XYZ by default in the first place.

If you want opinionated advice, I (@Julian) would recommend you perhaps copy the layout of a distribution, but not actually install any additional plugins until/unless you find one which solves a real problem -- in other words, install plugins one at a time as you find them, not in bulk.

All the above being said [LazyVim](https://github.com/LazyVim/LazyVim) (not to be confused with the package manager it uses, `lazy.nvim`) and [kickstart.nvim](https://github.com/nvim-lua/kickstart.nvim) both seem like good options for new users, and from what I (@Julian) have seen do not ship with lots of cruft. So use them if they suit you.

# Configuring `lean.nvim`

## Configuring End-Of-Line Behavior

Neovim will set [`endofline`](https://neovim.io/doc/user/options.html#'endofline') by default, ensuring that files always end with a line terminator.
You generally shouldn't modify this setting, particularly if you are contributing to Mathlib, which [ensures that VSCode has the behavior Neovim has by default in this manner](https://github.com/leanprover-community/mathlib4/blob/6c7310ca89838d20ba6f0fb3c6a6091ff46d5d4c/.vscode/settings.json#L8).

## Window & Text Widths

## Key Mappings

## Telescope and Workspace Navigation

### Ignoring Infoviews

`lean.nvim`'s infoviews are windows which show Lean's goal state in a buffer.
If you use a fuzzy finder such as [telescope.nvim](https://github.com/nvim-telescope/telescope.nvim) and use it to browse between open buffers, you may want to ignore these infoview buffers so that you don't accidentally open them in another window.
You can rely on the naming convention for these buffers, which looks like `lean://<stuff>` to filter them from search.

For example, for Telescope's [builtin buffer picker](https://github.com/nvim-telescope/telescope.nvim?tab=readme-ov-file#vim-pickers) you can make use of its `file_ignore_patterns` option.
Here's an example of a keybinding you could add to your Neovim configuration which binds `<leader>b` to search through buffers while ignoring infoview buffers:

```lua
vim.keymap.set('n', '<leader>b', function()
  return require('telescope.builtin').buffers{ file_ignore_patterns = { "lean://" } }
end, { desc = 'Fuzzy find a current Neovim buffer, ignoring lean.nvim infoviews.' })
```

### `olean`s and `ilean`s

## Language Server Functionality

# Interacting With Lean Files

## The Infoview

The infoview is the main interactive component of Lean.
It displays information about any current proof state, and can render additional interactive elements which Lean calls "widgets".

`lean.nvim`'s infoview is a *rich* neovim buffer -- it contains interactive elements beyond what is typical in a file.
It also automatically updates as you move through a Lean file.

### Toggling the Infoview

If you haven't configured `lean.nvim` to do otherwise, whenever you enter a Lean file, an infoview will automatically be opened.
If you wish to close it, you can call `require('lean.infoview').close()` or `require('lean.infoview').toggle()` (the latter of course can also be used to reopen it).
When mappings are enabled, toggling the infoview is bound to `<LocalLeader>i`.

### Customizing the Infoview

There are a number of settings you can configure to slightly tweak what you see in `lean.nvim`'s infoview.
These view options can be interactively tweaked by calling `require('lean.infovew').select_view_options()` which will open a *floating window* inside the infoview window.
When mappings are enabled, you can also use `<LocalLeader>v` to bring this window up from within any Lean window.
With the view options window open, use the `<Tab>` key to toggle any of the options from selected to unselected or vice versa.
Press `<Enter>` to confirm your selections and the infoview will update, or `<Esc>` will cancel your selection and leave the options as they were.
You can also use the `K` key on top of any option to get more information about what it configures.

### Jumping Into & Out of the Infoview

You can jump into the current infoview using the `require('lean.infoview').go_to()` function should you wish to navigate around it, copy things out of it, etc.
When mappings are enabled, this function is also bound to `<LocalLeader><Tab>` in normal mode from any Lean file.

## Handling Lean Restarts & Refreshing Dependencies

## Filetypes & Lean File Behavior

`lean.nvim` configures three [`filetypes`](https://neovim.io/doc/user/filetype.html#filetypes):

* `lean` for Lean source code files
* `leaninfo` for Lean infoviews
* `leanstderr` for windows opened to show error messages emitted on standard error by the Lean language server (this is much less common to interact with than the first two)

For any Neovim filetype, including the above, you can customize the behavior of buffers with the given filetype by adding your customizations to an [`ftplugin` file](https://neovim.io/doc/user/filetype.html#ftplugin-overrule).

For example, if you want to enable [spell checking](https://neovim.io/doc/user/spell.html#spell-quickstart) in Lean buffers, you might add the line `vim.wo.spell = true` to a file you can create at `~/.config/nvim/after/ftplugin/lean.lua`, which will run any time a buffer of type `lean` is opened.

## Code Actions

Lean will often send back *code actions*, which are small activatable editing operations that can be triggered to insert or change some text in your Lean file[^1].

Examples of tactics which often suggest code action are the `?` family of tactics, (`simp?`, `exact?`, `rw?`, etc.) which suggest a replacement for themselves (and the code action will perform the replacement):

https://github.com/user-attachments/assets/d49dd472-1859-47f6-8cd1-dd9567f8bfb4

This functionality isn't specific to Lean as a language, it works across any language server which sends code actions, so `lean.nvim` does not specifically interact or modify any functionality on your behalf here.
The relevant neovim function is called [`vim.lsp.buf.code_action`](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.code_action()).

So, how do you use them? The upcoming Neovim v0.11 will add default key mappings for this function (and a few others).
Specifically, the mapping is likely to be `gra` (see https://github.com/neovim/neovim/pull/28650).
If however you're not on a nightly version of neovim, or even if you are but dislike the default mapping, you should create your own mapping which simply calls this function.
Mine (@Julian)'s for instance is bound to [`<leader>a` in normal mode and `<C-a>` in insert mode](https://github.com/Julian/dotfiles/blob/7e3835590b248c55231a971b81bc0e72c2b2e5cb/.config/nvim/lua/plugins/lsp.lua#L62-L65).

You might also be interested in using the [actions-preview.nvim plugin](https://github.com/aznhe21/actions-preview.nvim) which can show a preview of what the code action will change before you have necessarily decided on one.

Furthermore, in VSCode these show up as visually indicated yellow lightbulbs. If you are a fan of these indicators you can mirror the VSCode functionality with [nvim-lightbulb](https://github.com/kosayoda/nvim-lightbulb).

## Syntax Highlighting

There are multiple bits of functionality working together to provide syntax highlighting of a Lean file (or generally often in any language).
Some functionality is provided by the Lean language server, and therefore is not specific to Neovim and should match the experience in VSCode (or other environments).
Some on the other hand *is* unique to `lean.nvim`.

In particular:

* Lean's language server has [support for sending semantic tokens](https://lean-lang.org/lean4/doc/semantic_highlighting.html?highlight=semantic#semantic-highlighting), which indicate specific and reliable information about what kind of Lean syntax is at various positions on the document.
  In Neovim the client side of this picture is [`vim.lsp.semantic_tokens`](https://neovim.io/doc/user/lsp.html#lsp-semantic_tokens).
  This syntax highlighting can take a moment to "show up", as when you open a file, a request is made to the Lean process running, and highlighting only appears when a response is received.
* `lean.nvim` defines "classic" vim syntax highlighting in [syntax files](https://neovim.io/doc/user/syntax.html#_2.-syntax-files).
  This syntax highlghting serves a few purposes: it kicks in immediately even before semantic token highlighting is available, and it occasionally "enriches" Lean semantic token highlighting in cases where the token information is less rich than one might want to differentiate different syntax.
* The Lean LSP supports *document highlighting* of references and of other bits of Lean syntax, discussed below.
* Experimental [tree-sitter](https://tree-sitter.github.io/) support for Lean was once attempted in [tree-sitter-lean](https://github.com/Julian/tree-sitter-lean), which provides yet another layer of syntax highlighting, but which for now has paused development, though it may be revisited at some point.
  The advantage of tree-sitter support is as a competitor for the aforementioned classic vim syntax -- of which it is both richer (supporting general grammars rather than vim's traditional regular expressions-based syntax files), easier to maintain and more general (being usable outside of Neovim).

### Document Highlighting

Besides "static" syntax highlghting, Lean supports highlighting certain parts of a `.lean` file via document highlighting.
For example, in this example code:

```lean
example : Nat := Id.run do
  let _ ← Id.run do return 1
  return 2
```

when the cursor is over the `return` on the second line, Lean will clarify that this `return` is from the immediately preceding `do` on the same line, whereas the `return` on the third line will highlight the surrounding `do` on line 1.

In Neovim, this functionality is handled by [`vim.lsp.buf.document_highlight`](https://neovim.io/doc/user/lsp.html#vim.lsp.buf.document_highlight()), which Neovim (nor `lean.nvim`) does *not* invoke automatically.
Instead, you may invoke it either via a keybinding, or by setting up an autocommand as suggested in the linked help documentation.

Specifically, adding the lines beginning below with `if client.supports_method` to your `LspAttach` handler will tell Neovim to show these document highlights [on `CursorHold`](https://neovim.io/doc/user/autocmd.html#CursorHold), i.e. after a number of seconds with the cursor not moving:

```lua
vim.api.nvim_create_autocmd("LspAttach", {
  callback = function(args)
    local client = vim.lsp.get_client_by_id(args.data.client_id)

  -- rest of your attach handler

  if client.supports_method('textDocument/documentHighlight') then
    vim.api.nvim_create_autocmd('CursorHold', {
      callback = vim.lsp.buf.document_highlight,
      buffer = args.buf,
      desc = 'Show document highlight on cursor hold.',
    })
    vim.api.nvim_create_autocmd('CursorMoved', {
      callback = vim.lsp.buf.clear_references,
      buffer = args.buf,
      desc = 'Clear highlights when the cursor moves.',
    })
  end
})
```

If you're adventurous and heavily rely on these highlights you could also attempt to perform them on `CursorMove` rather than `CursorHold`, though this will increase the amount of chatter between Neovim and the Lean server.
Alternatively, the ['updatetime' Neovim option](https://neovim.io/doc/user/options.html#'updatetime') controls how quickly Neovim fires the `CursorHold` event (and therefore how long before your autocommand would fire), but note that this setting is global and therefore will affect *any* `CusrorHold` autocommands defined.

## Using `lean.nvim` in Gitpod (& to Work On Mathlib4)

`lean.nvim` can be used in Gitpod in a manner similar to VSCode.
In particular, you can use `lean.nvim` to [contribute to Mathlib](https://github.com/leanprover-community/mathlib4/?tab=readme-ov-file#contributing).

The Mathlib GitPod support will already install the latest stable release of Neovim for you anytime you open a Mathlib workspace in GitPod by visiting https://gitpod.io/new/?editor=xterm#https://github.com/leanprover-community/Mathlib4.
The link above should automatically select `Terminal` (as opposed to VSCode) as your preferred editor, which is what you should use if you intend to use `lean.nvim`. After starting the workspace, you'll be dropped into a terminal with Mathlib cloned and where `nvim` will of course open Neovim.

The key additional requirement is to ensure you have your own dotfiles being installed on GitPod workspaces, and that your own dotfiles include a Neovim setup which depends on `lean.nvim`!
This setting is a GitPod-wide setting, with documentation [here on the GitPod site](https://www.gitpod.io/docs/configure/user-settings/dotfiles).
Set this setting once to a repository which contains your dotfiles, including a Neovim setup.
For example, for me (@Julian) I set this to https://github.com/Julian/dotfiles and thereby have these files cloned into every GitPod workspace.

### Enabling Support in Other Lean Projects

If you are maintaining a project downstream of Mathlib, or if you simply wish to ensure that GitPod support is present for your repository, be sure to install Neovim in your GitPod image.

You can simply copy paste the entire [Mathlib GitPod Dockerfile](https://github.com/leanprover-community/mathlib4/blob/cf35070bb02a05a6405bf8b62238aeacf0583ea0/.docker/gitpod/Dockerfile) or you should at least ensure your own image runs the equivalent of the installation command shown there:

```Dockerfile
# install neovim (for any lean.nvim user), via tarball since the appimage doesn't work for some reason, and jammy's version is ancient
RUN curl -s -L https://github.com/neovim/neovim/releases/download/stable/nvim-linux64.tar.gz | tar xzf - && sudo mv nvim-linux64 /opt/nvim
```

# FAQ

## Should I use `lean.nvim`?

While an unanswerable personal question in general, we certainly hope the answer is yes!

The main thing to be aware of is that `lean.nvim` is a hobby project maintained externally from Lean's core development, whereas the Lean VSCode extension is used by orders of magnitude more people and maintained by the same team developing the language itself.

The experience using `lean.nvim` isn't quite the same as it is using VSCode.
Besides fundamental differences in the editors (notably VSCode essentially embedding a full browser, which Lean widgets are free to rely on), `lean.nvim` also differs a bit in how fully polished it can feel.

This is due to all three of:

  * neovim plugins generally favoring programmatic configuration over graphical elements more typical in graphical IDEs
  * `lean.nvim` assuming you're generally familiar with Neovim functionality *outside* of use with Lean
  * `lean.nvim` being a hobby project

`lean.nvim` may require a bit more digging in order to make it work how you like.
If you are familiar with other Neovim plugins, this should be nothing terribly out of the ordinary.
If you aren't, this manual may help point you towards some of what you may want to know.

`lean.nvim` also leaves a bit more room for user customization, rather than trying to be a uniform setup for all users.
This is consistent with the idea that Neovim is a bit more like an editor *framework* rather than a fully baked editor.
Users often heavily customize it to fit the way they think.

All the above being said, there definitely are a group of people using `lean.nvim` to do productive work in Lean!

## What versions of `neovim` and / or Lean are supported by `lean.nvim`?
