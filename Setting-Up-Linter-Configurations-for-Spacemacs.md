# Installation
1. Make sure you already have installed `rubocop` gem according to the README instructions found on [this project's front page](https://github.com/gxaAlfie/Banana-Cop)
2. In your spacemacs editor type `SPC f e d` in normal mode to open your .spacemacs configuration
3. Uncomment `syntax-checking` under the `dotspacemacs-configuration-layers`
```emacs
(setq-default dotspacemacs-configuration-layers
  '((syntax-checking :variables
                     syntax-checking-enable-tooltips nil)))
```
4. type in `SPC f e R` in normal mode to apply the changes and then reload your spacemacs with `SPC q r`
5. Open a ruby file and type in `SPC e v` to verify your linter setup. If you see something like this:
```emacs
ruby-rubocop
  - may enable: yes
  - executable: Found at /home/user/.rvm/gems/ruby-2.6.0/bin/rubocop
  - configuration file: Found at "<your-project-root/.rubocop.yml>"
```
then your linter configuration is now all set and ready to be used.

# Notes:
- Emacs postips(inline error messages) seems to be broken on MacOS Mojave and has no workaround as of the moment of writing. The above configuration accounts for this thus writing the additional option `syntax-checking-enable-tootltips nil`. The error messages can be found on your powerline bar when you position your cursor to the offending code.

***

References:
1. Documentation for Syntax Checking Layer on: http://spacemacs.org/layers/+checkers/syntax-checking/README.html