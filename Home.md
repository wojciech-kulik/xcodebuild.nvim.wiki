## 1. Requirements

Below is a list of all dependencies. However, you don't have to install all of them in this step. 

**Neovim environment**

- [Neovim 0.9.5+][neovim]
- [telescope.nvim] to present pickers.
- [nui.nvim] to present floating code coverage report.
- [nvim-tree], [neo-tree], or [oil.nvim] to visually manage your project files.
- [nvim-dap] and [nvim-dap-ui] to debug apps.
- [nvim-treesitter] + Swift parser to show test results for tests written using [Quick] framework.

**External tools**

- [xcbeautify] to format Xcode logs (you can set a different tool or disable formatting in the config).
- [Xcodeproj] to manage project files within Neovim.
- [Ruby] to use [Xcodeproj] gem.
- [pymobiledevice3] to debug on physical devices and/or run apps on devices below iOS 17.
- [xcode-build-server] to make LSP work properly with xcodeproj/xcworkspace.
- [codelldb] to debug applications.
- [Xcode] to build, run, and test apps. Make sure that `xcodebuild` and `xcrun simctl` work correctly.
  Tested with Xcode 15 & 16.

&nbsp;

## 2. Install the plugin using your preferred package manager

💤 [lazy.nvim]

```lua
return {
  "wojciech-kulik/xcodebuild.nvim",
  dependencies = {
    "nvim-telescope/telescope.nvim",
    "MunifTanjim/nui.nvim",
    "nvim-tree/nvim-tree.lua", -- (optional) to manage project files
    "stevearc/oil.nvim", -- (optional) to manage project files
    "nvim-treesitter/nvim-treesitter", -- (optional) for Quick tests support (required Swift parser)
  },
  config = function()
    require("xcodebuild").setup({
        -- put some options here or leave it empty to use default settings
    })
  end,
}
```

Below `setup` you can add some bindings. Check out [here](https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Configuration#-suggested-key-bindings) for suggested key bindings.

&nbsp;

## 3. Install external tools

```bash
brew install xcode-build-server xcbeautify ruby pipx
gem install xcodeproj
pipx install pymobiledevice3
```

To quickly install all required tools you can run:

```bash
cd ~/.local/share/nvim/lazy/xcodebuild.nvim
make install
```

[lazy.nvim]: https://github.com/folke/lazy.nvim

&nbsp;

## 4. Setup Neovim for iOS development

I wrote an article that gathers all the steps required to set up Neovim from scratch to
develop iOS and macOS apps: [The Complete Guide To iOS & macOS Development In Neovim][ios-guide]. In the article,
you'll learn how to set up LSP, linter, formatter, and debugger.

You can also check out the sample Neovim configuration that I prepared for iOS development: [ios-dev-starter-nvim].

&nbsp;

## 5. Configure integrations

[Here][integrations] you can find all available integrations. Pick which one you want to use and configure them.

&nbsp;

## 6. Improve build time

Optionally, you can apply [this workaround](https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Tips-&-Tricks#%EF%B8%8Fimprove-build-time) to improve build time.

&nbsp;

## 7. Usage

Make sure to open your project's root directory and run `XcodebuildSetup` to configure it.
The plugin needs several information like project file, scheme, config, device, and test plan to
run commands.

Once the project is configured you can run `:XcodebuildPicker` to see all available actions.

Remember, that all the information are available in the help `:h xcodebuild`.
Every function is documented and described both in the help and in the code.

**API:** If you want to use functions directly instead of user commands, then please see
[xcodebuild.actions](../tree/main/lua/xcodebuild/actions.lua) module.

&nbsp;

**Useful Help Tags**

- `:h xcodebuild`
- `:h xcodebuild.config`
- `:h xcodebuild.keys`
- `:h xcodebuild.tools`
- `:h xcodebuild.commands`
- `:h xcodebuild.events`
- `:h xcodebuild.highlights`
- `:h xcodebuild.dap`

&nbsp;

> [!TIP] 
> I haven't finished moving all things here, so don't forget to also check out 
> [Tips & Tricks](https://github.com/wojciech-kulik/xcodebuild.nvim/discussions/categories/tips-tricks) 🤩

[ios-guide]: https://wojciechkulik.pl/ios/the-complete-guide-to-ios-macos-development-in-neovim
[ios-dev-starter-nvim]: https://github.com/wojciech-kulik/ios-dev-starter-nvim
[nvim-tree]: https://github.com/nvim-tree/nvim-tree.lua
[neo-tree]: https://github.com/nvim-neo-tree/neo-tree.nvim
[oil.nvim]: https://github.com/stevearc/oil.nvim
[nvim-dap]: https://github.com/mfussenegger/nvim-dap
[nvim-dap-ui]: https://github.com/rcarriga/nvim-dap-ui
[nvim-treesitter]: https://github.com/nvim-treesitter/nvim-treesitter
[nui.nvim]: https://github.com/MunifTanjim/nui.nvim
[telescope.nvim]: https://github.com/nvim-telescope/telescope.nvim
[neovim]: https://neovim.io
[lualine.nvim]: https://github.com/nvim-lualine/lualine.nvim
[xcbeautify]: https://github.com/tuist/xcbeautify
[xcodeproj]: https://github.com/CocoaPods/Xcodeproj
[ruby]: https://www.ruby-lang.org
[pymobiledevice3]: https://github.com/doronz88/pymobiledevice3
[xcode-build-server]: https://github.com/SolaWing/xcode-build-server
[codelldb]: https://github.com/vadimcn/codelldb
[xcode]: https://developer.apple.com/xcode/
[Quick]: https://github.com/Quick/Quick
[Integrations]: https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Integrations