Here you can find plugins recommended by others which you can add to your version of vim-ada.

# Formatting
Please, try to keep this list in alphabetical order.

Each plugin should be listed in that format:

`### PluginName`

`**Website:** [URL to the plugin website or source code repository]`

`**Description:** Short selected plugin description, can be take from the plugin website if author allow this.`

`**Notes:** Optional part. If you want to write why you want to recommend that plugin, write it here.`

`**Installation:** What must be added to the Vim/NeoVim configuration file to install the plugin.`

# List of recommended plugins

## AnyFold
**Website:** https://github.com/pseewald/vim-anyfold

**Description:** Generic folding mechanism and motion based on indentation. Fold anything that is structured into indented blocks. Quickly navigate between blocks.

**Instalation:** 

`Plug 'pseewald/vim-anyfold'`

## Todo.txt-vim
**Website:** https://github.com/dbeniamine/todo.txt-vim

**Description:** Todo.txt-vim is a plugin to manage todo.txt files it was initially designed by Freitass then forked and improved by David Beniamine.

**Instalation:** 

`Plug 'dbeniamine/todo.txt-vim'`

## VeBugger
**Website:** https://github.com/idanarye/vim-vebugger

**Description:** Vebugger is yet another debugger frontend plugin for Vim.

**Notes:** This plugin require another plugin, which must be build: vimproc https://github.com/Shougo/vimproc.vim

**Installation:** 

`Plug 'Shougo/vimproc.vim', {'do' : 'make'}`

`Plug 'idanarye/vim-vebugger'`