This page collects a number of additional links or snippets which may be helpful for Lean.

Feel free to add your own, or add links to your dotfiles.

Mathlib Style Linting
---------------------

The below configuration for [nvim-lint](https://github.com/mfussenegger/nvim-lint):

```lua
local lint = require('lint')

lint.linters.mathlib = {
  cmd = 'scripts/lint-style.py',
  stdin = false,
  stream = 'stdout',
  ignore_exitcode = true,
  parser = require('lint.parser').from_errorformat('::%trror file=%f\\,line=%l\\,code=ERR_%[A-Z]%\\+::ERR_%[A-Z]\\*:%m'),
}

lint.linters_by_ft = { lean3 = {'mathlib'} }
```

should work for showing [`mathlib` style lint](https://github.com/leanprover-community/mathlib/blob/master/scripts/lint-style.py) errors inline:

![linting](https://user-images.githubusercontent.com/329822/128485044-b2e0c740-0c8a-45ce-99dc-0c32bc0c6a9e.png)

Live Grep
---------

[Configuration](https://github.com/Julian/dotfiles/blob/317070220ab0ed2512d3190915aa1d1d98d1b161/.config/nvim/ftplugin/lean.lua#L4-L8)

[![asciicast](https://asciinema.org/a/ktWNbNm46cxi7cgIi0RPVANaF.svg)](https://asciinema.org/a/ktWNbNm46cxi7cgIi0RPVANaF)