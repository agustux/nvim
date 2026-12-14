# Minimal Neovim Config (vim.pack)
My extremely minimalistic neovim setup, utilizing the builtin vim.pack "manager". LSPs installed through pacman.

Heavily influenced by [ThePrimeagen](https://github.com/ThePrimeagen)'s Neovim tutorial and [init.lua](https://github.com/ThePrimeagen/init.lua).

Needed packages (for treesitter and LSPs):
```
sudo pacman -S --noconfirm tree-sitter-cli lua-language-server bash-language-server pyright clang markdown-oxide rust-analyzer
```
![Example](https://github.com/agustux/nvim/blob/main/assets/2026-09-08-112825_hyprshot.png)

## Plugins:
| Plugin | Purpose |
|---|---|
| telescope + telescope-fzf-native | Fuzzy Finder |
| nvim-treesitter | Syntax highlighting/indent via parsers |
| vim-fugitive | Git integration |
| nvim-lspconfig | LSP server configs |
| nvim-cmp + cmp-nvim-lsp | Completion engine + LSP source |
| LuaSnip | Snippet expansion/jumping |
| catppuccin | Colorscheme |
| harpoon | Fast file bookmarking/switching |
| lualine.nvim | Statusline, using catppuccin via "auto" theme |

## Keymaps:
Leader = `<Space>`

### Basics

| Key | Mode | Action |
|---|---|---|
| `jj` | insert | Escape |
| `<C-S-h>` / `<C-S-l>` | normal | Move to left/right window (e.g. diffsplit) |
| `<leader>pv` | normal | Open file explorer (netrw) |
| `<leader>s` | normal | Search & replace word under cursor |
| `<leader>x` | normal | chmod +x current file |
| `n` / `N` | normal | Next/prev search match, centered |
| `<leader>y` | normal, visual | Yank to system clipboard |
| `J` / `K` | visual | Move selected lines down/up |

### fugitive
 
| Key | Mode | Action |
|---|---|---|
| `<leader>gd` | normal | Vertical diff split (`:Gvdiffsplit`) |
| `<leader>gs` | normal | Git status |
 
### telescope
 
| Key | Mode | Action |
|---|---|---|
| `<C-p>` | normal | Find git files |
| `<leader>pf` | normal | Find files |
| `<leader>ps` | normal | Grep for string |
 
### harpoon
 
| Key | Mode | Action |
|---|---|---|
| `<C-e>` | normal | Toggle quick menu |
| `<C-h/j/k/l>` | normal | Jump to file 1-4 |
| `<leader>a` | normal | Add file to harpoon |
| `<leader>r` | normal | Remove file from harpoon |

### LSP (lsp-keymaps.lua)
 
| Key | Mode | Action |
|---|---|---|
| `<C-h>` | insert | Signature help |
| `<leader>ca` | normal | Code action |
| `<leader>d` | normal | Show diagnostic float |
| `<leader>j` / `<leader>k` | normal | Next/prev diagnostic |
| `<leader>rf` | normal | List references |
| `<leader>rn` | normal | Rename symbol |
| `<leader>ws` | normal | Workspace symbol search |
| `gd` | normal | Go to definition |
| `gD` | normal | Go to declaration |
| `gi` | normal | Go to implementation |
| `gt` | normal | Go to type definition |
| `K` | normal | Hover docs |
 
### nvim-cmp / LuaSnip
 
| Key | Mode | Action |
|---|---|---|
| `<C-n>` / `<C-p>` | insert | Next/prev completion item |
| `<C-Space>` | insert | Trigger completion |
| `<C-y>` | insert | Confirm completion |
| `<Tab>` / `<S-Tab>` | insert, select | Next item / snippet jump forward, prev / jump back |
