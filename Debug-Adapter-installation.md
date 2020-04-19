
## Python

Install [debugpy](https://github.com/microsoft/debugpy)

```
python -m venv path/to/virtualenvs/debugpy
path/to/virtualenvs/debugpy/bin/python -m pip install debugpy
```

Configure the adapter (see `:help dap-adapters`):


```
lua << EOF
local dap = require('dap')
dap.adapters.python = {
  type = 'executable';
  command = 'path/to/virtualenvs/debugpy/bin/python';
  args = { '-m', 'debugpy.adapter' };
}
EOF
```


```
lua << EOF
local dap = require('dap')
dap.configurations.python = {
  {
    type = 'python';
    request = 'launch';
    name = "Launch file";
    program = "${file}";
    pythonPath = function()
      local cwd = vim.fn.getcwd()
      if vim.fn.executable(cwd .. '/venv/bin/python') then
        return cwd .. '/venv/bin/python'
      elseif vim.fn.executable(cwd .. '/.venv/bin/python') then
        return cwd .. '/.venv/bin/python'
      else
        return '/usr/bin/python'
      end
    end;
  },
}
EOF
```


## Java

For Java there is [java-debug](https://github.com/microsoft/java-debug) which is an extension to [eclipse.jdt.ls](https://github.com/eclipse/eclipse.jdt.ls). The debug-adapter is launched via a LSP command. [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls) is a plugin which provides extension for the LSP client built-into neovim and provides [integration with nvim-dap](https://github.com/mfussenegger/nvim-jdtls#nvim-dap).
