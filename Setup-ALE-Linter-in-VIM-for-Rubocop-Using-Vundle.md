This guide starts after setting up `rubocop` gem and `.rubocop.yml`

# Installation
## Add Plugin to VIM Configuration File
In your `~/.vimrc`, add the following plugin.

```sh
call vundle#begin()
  ...
  Plugin 'w0rp/ale'
call vundle#end(
```

## Refresh VIM Configuration File
After updating your `~/.vimrc` file. Re-source it in the terminal to apply changes. 
```sh
source ~/.vimrc
```

You could also re-source the file in VIM in normal mode using this command.
```sh
:source $MYVIMRC
```

## Install Plugin
Type the following command in VIM in normal mode. This will install the plugin

```sh
:PluginInstall
```

# Configuration
## General Configuration
After installing the plugin, add the following configuration in the `~/.vimrc` file.

```sh
" ALE
let g:ale_linters = {
\  'ruby': ['rubocop'],
\ }
```

## Suggestions
Other configuration options you might find useful for this

```sh
# This will make ALE lint on save only
let g:ale_lint_on_text_changed = 'never'

# This will make ALE not lint on file open
let g:ale_lint_on_enter = 0
```

------
After adding these configurations, you should be able to start linting ruby code with Rubocop using ALE.