The following creates a user command, named `RunScriptWithArgs` that accepts shell expanded arguments, and spawns a DAP session for the process. The configuration uses the `type = vim.bo.filetype` - i.e chosen automatically according to your currently edited buffer's `&filetype`. The arguments are expanded using `expand()` which expands wildcards and environment variables (see `:help expand()`).

The keymap defined at the end makes typing that command faster, and also helps you in terms of command line history - in case you run the script you are editing with the same arguments over and over.

```lua
vim.api.nvim_create_user_command("RunScriptWithArgs", function(t)
	-- :help nvim_create_user_command
	args = vim.split(vim.fn.expand(t.args), '\n')
	approval = vim.fn.confirm(
		"Will try to run:\n    " ..
		vim.bo.filetype .. " " ..
		vim.fn.expand('%') .. " " ..
		t.args .. "\n\n" ..
		"Do you approve? ",
		"&Yes\n&No", 1
	)
	print("approval is " .. tostring(approval))
	if approval == 1 then
		dap.run({
			type = vim.bo.filetype,
			request = 'launch',
			name = 'Launch file with custom arguments (adhoc)',
			program = '${file}',
			args = args,
		})
	end
end, {
	complete = 'file',
	nargs = '*'
})
vim.keymap.set('n', '<leader>R', ":RunScriptWithArgs ")
```