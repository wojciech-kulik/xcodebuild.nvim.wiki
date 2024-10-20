## ✨  All Features

- [x] Support for iOS, iPadOS, watchOS, tvOS, visionOS, and macOS.
- [x] Project-based configuration.
- [x] Project Manager to deal with project files without using Xcode.
- [x] Test Explorer to visually present a tree with all tests and results.
- [x] Built using official command line tools like `xcodebuild` and `xcrun simctl`.
- [x] Actions to build, run, debug, and test apps on simulators and physical devices.
- [x] Buffer integration with test results (code coverage, success & failure marks, duration,
      extra diagnostics).
- [x] Code coverage report with customizable levels.
- [x] Advanced log parser to detect all errors, warnings, and failing tests.
- [x] [nvim-tree], [neo-tree], and [oil.nvim] integration that automatically reflects
      all file tree operations and updates Xcode project.
- [x] [nvim-dap] integration to let you easily build, run, and debug apps.
- [x] [nvim-dap-ui] integration to show app logs in the console window.
- [x] [lualine.nvim] integration to show selected device, test plan, and other project settings.
- [x] [swift-snapshot-testing] integration to present diff views for failing snapshot tests.
- [x] [Quick] integration to show test results for tests written using [Quick] framework.
- [x] Auto-detection of the target membership for new files.
- [x] Picker with all available plugin actions.
- [x] Highly customizable (many config options, auto commands, highlights, and user commands).

&nbsp;

## ✨  Features Availability

|             | Device (iOS <17) | Device (iOS 17+) | via Network (<17 / 17+) | Simulator | MacOS |
| :---------: | :--------------: | :--------------: | :---------------------: | :-------: | :---: |
|    build    |        🛠️        |        ✅        |         ❌ / ✅         |    ✅     |  ✅   |
| (un)install |        🛠️        |        ✅        |         🛠️ / ✅         |    ✅     |  ❌   |
|   launch    |        🛠️        |        ✅        |         🛠️ / ✅         |    ✅     |  ✅   |
|  run tests  |        🛠️        |        ✅        |         ❌ / ✅         |    ✅     |  ✅   |
|    debug    |        🛠️        |      🔐 🛠️       |           ❌            |    ✅     |  ✅   |
| debug tests |        ❌        |        ❌        |           ❌            |    ✅     |  ✅   |
|  app logs   |        🪲        |        🪲        |           ❌            |    ✅     |  🪲   |

🔐 - requires passwordless `sudo` permission for `tools/remote_debugger` script (see below).

🛠️ - available if [pymobiledevice3] is installed.

🪲 - available while debugging.

&nbsp;

## 🌳  File Tree Integration

Xcodebuild.nvim is integrated with [nvim-tree], [neo-tree], and [oil.nvim] to let you manage your
project and files in a convenient way.

Every change in the file tree presented by these plugins will be automatically reflected in the
Xcode project file.

Additionally, the Project Manager will try predicting targets for newly created files based on their location.
If you prefer to select targets manually, you can always disable it in the configuration using
`integrations.nvim_tree.guess_target` or `integrations.oil_nvim.guess_target`.

https://github.com/wojciech-kulik/xcodebuild.nvim/assets/3128467/ed7d2d2e-eaa4-44ea-a1e6-0027ace4fb97

&nbsp;

## 📦  SPM Development

This plugin supports only applications. However, if you develop Swift Package for one of
supported platforms, you can easily use this plugin by creating a sample iOS/macOS project in your root
directory and by adding your package as a dependency.

[nvim-tree]: https://github.com/nvim-tree/nvim-tree.lua
[neo-tree]: https://github.com/nvim-neo-tree/neo-tree.nvim
[oil.nvim]: https://github.com/stevearc/oil.nvim
[nvim-dap]: https://github.com/mfussenegger/nvim-dap
[nvim-dap-ui]: https://github.com/rcarriga/nvim-dap-ui
[nvim-treesitter]: https://github.com/nvim-treesitter/nvim-treesitter
[nui.nvim]: https://github.com/MunifTanjim/nui.nvim
[telescope.nvim]: https://github.com/nvim-telescope/telescope.nvim
[lualine.nvim]: https://github.com/nvim-lualine/lualine.nvim
[swift-snapshot-testing]: https://github.com/pointfreeco/swift-snapshot-testing
[Quick]: https://github.com/Quick/Quick
[pymobiledevice3]: https://github.com/doronz88/pymobiledevice3