## 1. Requirements

Below is a list of all dependencies. However, you don't have to install all of them in this step. 

**Neovim environment**

- [Neovim 0.9.5+][neovim]
- [telescope.nvim], [fzf-lua], or [snacks.nvim] to present pickers.
- [nui.nvim] to present floating code coverage report.
- [snacks.nvim] to show previews for SwiftUI, UIKit, and AppKit views.
- [nvim-tree], [neo-tree], or [oil.nvim] to visually manage your project files.
- [nvim-dap] and [nvim-dap-ui] to debug apps.
- [nvim-treesitter] + Swift parser to show test results for tests written using [Quick] framework.

**External tools**

- [xcbeautify] to format Xcode logs (you can set a different tool or disable formatting in the config).
- [Xcodeproj] to manage project files within Neovim.
- [Ruby] to use [Xcodeproj] gem.
- [pymobiledevice3] to debug on physical devices and/or run apps on devices below iOS 17.
- [jq] to extract some information from [pymobiledevice3].
- [xcode-build-server] to make LSP work properly with xcodeproj/xcworkspace.
- [codelldb] to debug applications.
- [ripgrep] to find matching test files when using Swift Testing framework.
- [coreutils] to print macOS app logs without attaching debugger.
- [Xcode] to build, run, and test apps. Make sure that `xcodebuild` and `xcrun simctl` work correctly.
  Tested with Xcode 15+.

&nbsp;

## 2. Install plugin

💤 [lazy.nvim]

```lua
return {
  "wojciech-kulik/xcodebuild.nvim",
  dependencies = {
    -- Uncomment a picker that you want to use, snacks.nvim might be additionally 
    -- useful to show previews and failing snapshots.

    -- You must select at least one:
    -- "nvim-telescope/telescope.nvim",
    -- "ibhagwan/fzf-lua",
    -- "folke/snacks.nvim", -- (optional) to show previews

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

Below `setup` you can add some bindings. Check out [suggested key bindings](https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Configuration#-suggested-key-bindings).

&nbsp;

## 3. Install external tools

```bash
brew install xcode-build-server xcbeautify ruby pipx rg jq coreutils
gem install xcodeproj
pipx install pymobiledevice3
```

To quickly install all required tools you can run:

```bash
cd ~/.local/share/nvim/lazy/xcodebuild.nvim
make install
```

&nbsp;

## 4. Setup Neovim for iOS development

Follow the guide: [Neovim Configuration](https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Neovim-Configuration).

&nbsp;

## 5. Configure integrations

Check out [available integrations][integrations] and pick which one you want to use.

&nbsp;

## 6. Improve build time

If you use Xcode version below 26, you can apply [this workaround](https://github.com/wojciech-kulik/xcodebuild.nvim/wiki/Tips-&-Tricks#%EF%B8%8Fimprove-build-time) to improve build time.

&nbsp;

## 7. Usage

Make sure to start Neovim in your project's root directory and run `XcodebuildSetup` to configure it.
The plugin needs several information like project file, scheme, config, device, and test plan to
run commands.

If the list of devices is empty, please check out the issue [#285](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/285).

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

[lazy.nvim]: https://github.com/folke/lazy.nvim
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
[fzf-lua]: https://github.com/ibhagwan/fzf-lua/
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
[ripgrep]: https://github.com/BurntSushi/ripgrep
[jq]: https://github.com/jqlang/jq
[snacks.nvim]: https://github.com/folke/snacks.nvim
[coreutils]: https://formulae.brew.sh/formula/coreutils