# Configuration Cookbook

This page is for various configuration snippets that might be useful.




## Map `K` to hover while session is active.


```lua
local dap = require('dap')
local api = vim.api
local keymap_restore = {}
dap.custom_event_handlers['event_initialized']['me'] = function()
  for _, buf in pairs(api.nvim_list_bufs()) do
    local keymaps = api.nvim_buf_get_keymap(buf, 'n')
    for _, keymap in pairs(keymaps) do
      if keymap.lhs == "K" then
        table.insert(keymap_restore, keymap)
        api.nvim_buf_del_keymap(buf, 'n', 'K')
      end
    end
  end
  api.nvim_set_keymap(
    'n', 'K', '<Cmd>lua require("dap.ui.variables").hover()<CR>', { silent = true })
end

dap.custom_event_handlers['event_terminated']['me'] = function()
  for _, keymap in pairs(keymap_restore) do
    api.nvim_buf_set_keymap(
      keymap.buffer,
      keymap.mode,
      keymap.lhs,
      keymap.rhs,
      { silent = keymap.silent == 1 }
    )
  end
  keymap_restore = {}
end
```


## Reload `dap.configuration` before starting a debug session

If you edit your `dap.configuration` and want to easily reload it, something like the following might come in handy.

- this file is `~/.config/nvim/lua/dap_setup.lua`
- dap.configuration is set in `~/.config/nvim/lua/dap_python.lua`
- make sure to adjust all occurences of `dap_python` and `dap_setup` respectively

```lua
local M = {}
local dap =  require'dap'

function M.reload_continue()
    package.loaded['dap_python'] = nil
    require'dap_python'
    dap.continue()
end

local opts = { noremap=false, silent=true }

-- <Leader>ec to continue
vim.api.nvim_buf_set_keymap( 0, 'n', '<Leader>ec',
       '<cmd>lua require"dap".continue()<CR>', opts)

-- <Leader>ec to reload and then continue
vim.api.nvim_buf_set_keymap(0, 'n', '<Leader>eC',
    '<cmd>lua require"dap_setup".reload_continue()<CR>', opts)

return M
```