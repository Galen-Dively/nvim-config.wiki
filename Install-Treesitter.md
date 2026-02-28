# Overview

Treesitter is a lazy plugin used for simple syntax highlighting of a varierty of languages. 

# Installing Treesitter
1. Create file in ~/.config/nvim/lua/plugins called treesitter.lua
2. Add the following
```lua
return {
  {
    "nvim-treesitter/nvim-treesitter",
    build = ":TSUpdate",
    lazy = false,
    config = function()
      require("nvim-treesitter.config").setup({
        ensure_installed = { "python", "lua", "bash", "json", "yaml", "toml", "markdown" },
        highlight = { enable = true },
        indent = { enable = true },
      })
    end,
  },
}
```
# Installing Languages
For some reason the ensure_installed part did not install those languages for me but langauges can be install using the follwoung command
```
:TSInstall language
```


