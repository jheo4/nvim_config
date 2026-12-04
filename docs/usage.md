# Neovim Usage Guide

## Discovering Keys

- The default `<leader>` key is Space. Press it and pause to open the which-key menu.
- The menu shows available next keys and their descriptions. Press a listed key to continue, or press `Esc` to cancel.
- Key names are case-sensitive. For example, `<leader>uF` means Space, `u`, then uppercase `F` (Shift+f).

## Formatting

- Run `:LazyFormatInfo` to see whether autoformat is enabled and which formatter is active for the current buffer.
- `<leader>uF` toggles autoformat for the current buffer. `<leader>uf` toggles it globally.
- `<leader>cf` formats the current buffer immediately. Review the diff before accepting broad changes.
- Python buffers start with format-on-save disabled. Use `<leader>uF` to enable it for a Python buffer when wanted.
- Toggling autoformat only affects future saves; it does not undo changes already made by a formatter.
- Saving C/C++, Lua, Python, shell, HCL/Terraform, or Protobuf files removes trailing whitespace before writing; this applies to `:w` and `:wq`. Markdown and other filetypes are left unchanged.
- Run `:Clear` to remove trailing whitespace manually from the current buffer.

## LSP Shortcuts

These mappings are available when an LSP server is attached to the buffer. They are defined in [`lua/config/autocmds.lua`](../lua/config/autocmds.lua).

| Key | Action |
| --- | --- |
| `gd` | Go to definition |
| `gD` | Go to declaration |
| `gi` | Go to implementation |
| `gt` | Go to type definition |
| `gR` | Find references |
| `K` | Show hover documentation |
| `<leader>ca` | Show code actions |
| `<leader>rn` | Rename symbol |
| `<leader>d` | Show diagnostics for the current line |
| `<leader>D` | Show diagnostics for the current buffer |
| `<leader>rs` | Restart the LSP server |

## Copilot and Surround

The custom Copilot insert-mode mappings are defined in [`lua/config/keymaps.lua`](../lua/config/keymaps.lua):

- `Ctrl+]` accepts the current Copilot suggestion line.
- `Ctrl+Right` accepts the next Copilot suggestion word.

The `mini.surround` mappings are defined in [`lua/plugins/mini-surround.lua`](../lua/plugins/mini-surround.lua):

- `sa` add a surrounding pair.
- `sd` delete a surrounding pair.
- `sf` / `sF` find a surrounding pair to the right / left.
- `sh` highlight a surrounding pair.
- `sr` replace a surrounding pair.
- `sn` update the search range.

Use the which-key menu to discover other LazyVim and plugin mappings without memorizing them.
