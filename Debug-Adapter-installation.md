
### Contents

- [C/C++/Rust (via lldb-vscode)](#ccrust-via-lldb-vscode)
- [C/C++/Rust (via vscode-cpptools)](#ccrust-via-vscode-cpptools)
- [Go](#Go)
- [Go (using delve directly)](#go-using-delve-directly)
- [Java](#Java)
- [Mockdebug](#Mockdebug)
- [Python](#Python)
- [Ruby](#Ruby)
- [Dart](#Dart)
- [Haskell](#Haskell)
- [Javascript/Node](#Javascript)
- [PHP](#PHP)
- [Scala](#Scala)
- [Neovim Lua](#neovim-lua)
- [.NET (csharp, etc.)](#Dotnet)

---


Some examples below are in lua, if you want to set up `nvim-dap` in a `.vim` file, you have to wrap the code blocks like this:

```
lua <<EOF
-- lua code goes here
EOF
```

See `:help lua-commands`


## Python


Install [debugpy](https://github.com/microsoft/debugpy)

```
python -m venv path/to/virtualenvs/debugpy
path/to/virtualenvs/debugpy/bin/python -m pip install debugpy
```

You can then either use [nvim-dap-python][1] - it comes with adapter and configurations definitions - or define them manually as follows:


```lua
local dap = require('dap')
dap.adapters.python = {
  type = 'executable';
  command = 'path/to/virtualenvs/debugpy/bin/python';
  args = { '-m', 'debugpy.adapter' };
}
```


```lua
local dap = require('dap')
dap.configurations.python = {
  {
    -- The first three options are required by nvim-dap
    type = 'python'; -- the type here established the link to the adapter definition: `dap.adapters.python`
    request = 'launch';
    name = "Launch file";

    -- Options below are for debugpy, see https://github.com/microsoft/debugpy/wiki/Debug-configuration-settings for supported options

    program = "${file}"; -- This configuration will launch the current file if used.
    pythonPath = function()
      -- debugpy supports launching an application with a different interpreter then the one used to launch debugpy itself.
      -- The code below looks for a `venv` or `.venv` folder in the current directly and uses the python within.
      -- You could adapt this - to for example use the `VIRTUAL_ENV` environment variable.
      local cwd = vim.fn.getcwd()
      if vim.fn.executable(cwd .. '/venv/bin/python') == 1 then
        return cwd .. '/venv/bin/python'
      elseif vim.fn.executable(cwd .. '/.venv/bin/python') == 1 then
        return cwd .. '/.venv/bin/python'
      else
        return '/usr/bin/python'
      end
    end;
  },
}
```


## Java

For Java there is [java-debug](https://github.com/microsoft/java-debug) which is an extension to [eclipse.jdt.ls](https://github.com/eclipse/eclipse.jdt.ls). The debug-adapter is launched via a LSP command. [nvim-jdtls](https://github.com/mfussenegger/nvim-jdtls) is a plugin which provides extension for the LSP client built-into neovim and provides [integration with nvim-dap](https://github.com/mfussenegger/nvim-jdtls#nvim-dap).


## C/C++/Rust (via [vscode-cpptools](https://github.com/Microsoft/vscode-cpptools))

I recommend using lldb-vscode (see next section) which does not require you to download a vscode extension.

Install [vscode-cpptools](https://github.com/Microsoft/vscode-cpptools). You can do this by downloading the [VS Code extension](https://github.com/microsoft/vscode-cpptools/releases) and unpack it somewhere. Lazy people can install their debug adapters by using [vimspector](https://github.com/puremourning/vimspector):

```vim
    Plug 'puremourning/vimspector', { 'do': 'python3 install_gadget.py --enable-c'}
``` 
Configuration for the debug adapter (adapt `command` if you are not using vimspector`)
```lua
    local dap = require 'dap'
    dap.adapters.cpp = {
        type = 'executable',
        name = "cppdbg",
        command = vim.api.nvim_get_runtime_file("gadgets/linux/vscode-cpptools/debugAdapters/OpenDebugAD7", false)[1], --  // ensure that vimspector is located inside the nvim runtime folder 
        args = {},
        attach = {
            pidProperty = "processId",
            pidSelect = "ask"
        }
    }
```


Create a small function and commands to launch the debug adapter (adapt to your own needs! E.g. remove `dap.repl.open()`.)
```lua
-- In a file lua/my_debug.lua
local M = {}
local last_gdb_config

M.start_c_debugger = function(args, mi_mode, mi_debugger_path)
    local dap = require "dap"
    if args and #args > 0 then
        last_gdb_config = {
            type = "cpp",
            name = args[1],
            request = "launch",
            program = table.remove(args, 1),
            args = args,
            cwd = vim.fn.getcwd(),
            env = {"VAR1=value1", "VAR2=value"}, -- environment variables are set via `ENV_VAR_NAME=value` pairs
            externalConsole = true,
            MIMode = mi_mode or "gdb",
            MIDebuggerPath = mi_debugger_path
          }
    end

    if not last_gdb_config then
        print('No binary to debug set! Use ":DebugC <binary> <args>" or ":DebugRust <binary> <args>"')
        return
    end

    dap.run(last_gdb_config)
    dap.repl.open()
end

return M
```

When you encounter the following error,
```
Stopping due to fatal error: FileNotFoundException: Could not find file "nvim-dap.ad7Engine.json"
```
you should rename cppdbg.ad7Engine.json to nvim-dap.ad7Engine.json in 'extension/debugAdapters/bin'.


```lua
-- in your init.lua (or copy the lines with command! in your init.vim)
vim.cmd [[
    command! -complete=file -nargs=* DebugC lua require "my_debug".start_c_debugger({<f-args>}, "gdb")
]]
vim.cmd [[
    command! -complete=file -nargs=* DebugRust lua require "my_debug".start_c_debugger({<f-args>}, "gdb", "rust-gdb")
]]
```
Now you should be able to debug a Rust or C/C++ binary (compiled with `-g` flag!) with a vim command `:DebugC main "Hello World!"` or `:DebugRust target/debug/myrustprogram`. `:DebugC` will remember your last target. So you can leave away the arguments when using it the second time. 

The first time you run it, the debug adapter will complain about a missing file `nvim-dap.something`. Just create this file. It is already there but has the name `cppdbg.something`.


## C/C++/Rust (via lldb-vscode)

Modern LLVM installations come with a binary called `lldb-vscode` (or `lldb-vscode-11`).

Adapter:

```lua
local dap = require('dap')
dap.adapters.lldb = {
  type = 'executable',
  command = '/usr/bin/lldb-vscode', -- adjust as needed
  name = "lldb"
}
```


Configurations:

```lua
local dap = require('dap')
dap.configurations.cpp = {
  {
    name = "Launch",
    type = "lldb",
    request = "launch",
    program = function()
      return vim.fn.input('Path to executable: ', vim.fn.getcwd() .. '/', 'file')
    end,
    cwd = '${workspaceFolder}',
    stopOnEntry = false,
    args = {},
    runInTerminal = true,
  },
}


-- If you want to use this for rust and c, add something like this:

dap.configurations.c = dap.configurations.cpp
dap.configurations.rust = dap.configurations.cpp
```

If you want to be able to attach to running processes, add another configuration entry like described here:

- https://github.com/mfussenegger/nvim-dap/wiki/Cookbook#pick-a-process


You can find more configurations options here:

- https://github.com/llvm/llvm-project/tree/main/lldb/tools/lldb-vscode#configurations
- https://github.com/llvm/llvm-project/blob/release/11.x/lldb/tools/lldb-vscode/package.json


### Environment variables


`lldb-vscode` by default doesn't inherit the environment variables from the parent. If you want to inherit them, add the `env` property definition below to your `configurations` entries.

```lua
  env = function()
    local variables = {}
    for k, v in pairs(vim.fn.environ()) do
      table.insert(variables, string.format("%s=%s", k, v))
    end
    return variables
  end,
```


## Mockdebug

Vscode offers a [mock implementation for a debug adapter for testing](https://github.com/Microsoft/vscode-mock-debug). It can "debug" READMEs.

Clone the repo and run npm:

```bash
git clone https://github.com/Microsoft/vscode-mock-debug.git
cd vscode-mock-debug
npm install
```

Add the adapter and configuration:

```lua
  local dap = require "dap"
  dap.adapters.markdown = {
    type = "executable",
    name = "mockdebug",
    command = "node",
    args = {"./out/debugAdapter.js"},
    cwd = "path/to/vscode-mock-debug/"
  }

  dap.configurations.markdown = {
     {
        type = "mock",
        request = "launch",
        name = "mock test",
        program = "/path/to/a/readme.md",
        stopOnEntry = true,
        debugServer = 4711
     }
   }
```

## Go

- Install [delve](https://github.com/go-delve/delve/tree/master/Documentation/installation)
  - `go get github.com/go-delve/delve/cmd/dlv`
  - or via package manager (`pacman -S delve`)
- Install [vscode-go](https://github.com/golang/vscode-go)
  - `git clone https://github.com/golang/vscode-go`
  - `cd vscode-go`
  - `npm run compile`

- Add the adapter and configuration:


```lua
dap.adapters.go = {
  type = 'executable';
  command = 'node';
  args = {os.getenv('HOME') .. '/dev/golang/vscode-go/dist/debugAdapter.js'};
}
dap.configurations.go = {
  {
    type = 'go';
    name = 'Debug';
    request = 'launch';
    showLog = false;
    program = "${file}";
    dlvToolPath = vim.fn.exepath('dlv')  -- Adjust to where delve is installed
  },
}
```

## Go (using delve directly)

Newer version of delve experimentally implement the DAP directly so that it can be used without installing vscode-go.
[More info](https://github.com/go-delve/delve/blob/master/Documentation/usage/dlv_dap.md)

Install delve:

- `go get -u github.com/go-delve/delve/cmd/dlv`
- or via package manager. For example `pacman -S delve`


```lua
  dap.adapters.go = function(callback, config)
    local handle
    local pid_or_err
    local port = 38697
    handle, pid_or_err =
      vim.loop.spawn(
      "dlv",
      {
        args = {"dap", "-l", "127.0.0.1:" .. port},
        detached = true
      },
      function(code)
        handle:close()
        print("Delve exited with exit code: " .. code)
      end
    )
    -- Wait 100ms for delve to start
    vim.defer_fn(
      function()
        --dap.repl.open()
        callback({type = "server", host = "127.0.0.1", port = port})
      end,
      100)


    --callback({type = "server", host = "127.0.0.1", port = port})
  end
  -- https://github.com/go-delve/delve/blob/master/Documentation/usage/dlv_dap.md
  dap.configurations.go = {
    {
      type = "go",
      name = "Debug",
      request = "launch",
      program = "${file}"
    }
  }
dap.configurations.go = {
	{
		type = "go",
		name = "Debug",
		request = "launch",
		program = "${file}"
	},
	{
		type = "go",
		name = "Debug test", -- configuration for debugging test files
		request = "launch",
		mode = "test",
		program = "${file}"
	},
}
```

You may also start up delve manually (delete the spawn command in above config
```bash
dlv dap -l 127.0.0.1:38697 --log --log-output="dap"
```

## Ruby

- Install [readapt](https://github.com/castwide/readapt)
- Add the adapter and configuration:

```lua
local dap = require('dap')
dap.adapters.ruby = {
  type = 'executable';
  command = 'bundle';
  args = {'exec', 'readapt', 'stdio'};
}

dap.configurations.ruby = {
  {
    type = 'ruby';
    request = 'launch';
    name = 'Rails';
    program = 'bundle';
    programArgs = {'exec', 'rails', 's'};
    useBundler = true;
  },
}
```

## Dart
See https://github.com/puremourning/vimspector/issues/4 for reference.

This installation might change over time as the debugger doesn't officially support
being used as a standalone, but the maintainer is trying to be accomodating however the path to the executable
or the variables might change in the future

ensure you have `node` installed

  - git clone [`Dart-Code`](https://github.com/Dart-Code/Dart-Code) (the debug adapter is not avaliable as a standalone)
  - cd into the `Dart-Code` directory and run `npx webpack --mode production`
  - this will create `out/dist/debug.js` which is the executable file

*NOTE*: your `flutterSdkPath` might not be in `~/` this can vary depending on your installation method e.g. `snap`

```lua
  dap.adapters.dart = {
    type = "executable",
    command = "node",
    args = {"<path-to-Dart-Code>/out/dist/debug.js", "flutter"}
  }
  dap.configurations.dart = {
    {
      type = "dart",
      request = "launch",
      name = "Launch flutter",
      dartSdkPath = os.getenv('HOME').."/flutter/bin/cache/dart-sdk/",
      flutterSdkPath = os.getenv('HOME').."/flutter",
      program = "${workspaceFolder}/lib/main.dart",
      cwd = "${workspaceFolder}",
    }
  }

```


## Haskell

- Install [haskell-debug-adapter][2]
  - `stack install haskell-dap ghci-dap haskell-debug-adapter`
- Add the adapter and configuration:


```lua
dap.adapters.haskell = {
  type = 'executable';
  command = 'haskell-debug-adapter';
  args = {'--hackage-version=0.0.33.0'};
}
dap.configurations.haskell = {
  {
    type = 'haskell',
    request = 'launch',
    name = 'Debug',
    workspace = '${workspaceFolder}',
    startup = "${file}",
    stopOnEntry = true,
    logFile = vim.fn.stdpath('data') .. '/haskell-dap.log',
    logLevel = 'WARNING',
    ghciEnv = vim.empty_dict(),
    ghciPrompt = "λ: ",
    -- Adjust the prompt to the prompt you see when you invoke the stack ghci command below 
    ghciInitialPrompt = "λ: ",
    ghciCmd= "stack ghci --test --no-load --no-build --main-is TARGET --ghci-options -fprint-evld-with-show",
  },
}
```

## Javascript


- Install [node-debug2][3]
  - `git clone https://github.com/microsoft/vscode-node-debug2.git`
  - `cd vscode-node-debug2`
  - `npm install`
  - `gulp build`

- Add the adapter and configuration:


```lua
dap.adapters.node2 = {
  type = 'executable',
  command = 'node',
  args = {os.getenv('HOME') .. '/dev/microsoft/vscode-node-debug2/out/src/nodeDebug.js'},
}
dap.configurations.javascript = {
  {
    type = 'node2',
    request = 'launch',
    program = '${file}',
    cwd = vim.fn.getcwd(),
    sourceMaps = true,
    protocol = 'inspector',
    console = 'integratedTerminal',
  },
}
```


Using [vscode-js-debug](https://github.com/microsoft/vscode-js-debug) instead
of [node-debug2][3] is not supported because it requires undocumented
debug-adapter-protocol extensions.

## PHP

Install [vscode-php-debug](https://github.com/xdebug/vscode-php-debug):
 - `git clone https://github.com/xdebug/vscode-php-debug.git`
 - `cd vscode-php-debug`
 - `npm install && npm run build`

If you have not configured Xdebug, read **Installation** at
[vscode-php-debug](https://github.com/xdebug/vscode-php-debug#installation).
 
Add the adapter configuration:
```lua
dap.adapters.php = {
  type = 'executable',
  command = 'node',
  args = { '/path/to/vscode-php-debug/out/phpDebug.js' }
}

dap.configurations.php = {
  {
    type = 'php',
    request = 'launch',
    name = 'Listen for Xdebug',
    port = 9000
  }
}
```
Supported configuration options for PHP can be found under *Supported launch.json settings* at the
[vscode-php-debug](https://github.com/xdebug/vscode-php-debug#supported-launchjson-settings) repo.

## Scala

Possible via [nvim-metals](https://github.com/scalameta/nvim-metals)


## Neovim Lua

Possible via [one-small-step-for-vimkind][4]


## Dotnet

Install [netcoredbg](https://github.com/Samsung/netcoredbg), either via:

 - Your package manager
 - Downloading it from the release page and extracting it to a folder
 - Building from source by following the instructions in the netcoredbg repo.


Add the adapter configuration:

```lua

dap.adapters.netcoredbg = {
  type = 'executable',
  command = '/path/to/dotnet/netcoredbg/netcoredbg',
  args = {'--interpreter=vscode'}
}
```

Add a configuration:

```lua
dap.configurations.cs = {
  {
    type = "netcoredbg",
    name = "launch - netcoredbg",
    request = "launch",
    program = function()
        return vim.fn.input('Path to dll', vim.fn.getcwd() .. '/bin/Debug/', 'file')
    end,
  },
}
```


[1]: https://github.com/mfussenegger/nvim-dap-python
[2]: https://github.com/phoityne/haskell-debug-adapter
[3]: https://github.com/microsoft/vscode-node-debug2
[4]: https://github.com/jbyuki/one-small-step-for-vimkind

