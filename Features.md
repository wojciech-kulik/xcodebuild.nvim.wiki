## ✨  All Features

- [x] Support for iOS, iPadOS, watchOS, tvOS, visionOS, and macOS.
- [x] Support for Swift Packages (building & testing).
- [x] Project-based configuration.
- [x] Project Manager to deal with project files without using Xcode.
- [x] Assets Manager to manage images, colors, and data assets.
- [x] Test Explorer to visually present a tree with all tests and results.
- [x] Built using official command line tools like `xcodebuild` and `xcrun simctl`.
- [x] Actions to build, run, debug, and test apps on simulators and physical devices.
- [x] Previews for SwiftUI, UIKit, and AppKit views.
- [x] Environment variables and run arguments management.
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
- [x] [Swift Testing] integration to show test results for tests written using [Swift Testing] framework. See [#222](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/222).
- [x] [Swift Macros] approval flow.
- [x] Auto-detection of the target membership for new files.
- [x] Picker with all available plugin actions.
- [x] Symbolication of crash call stack.
- [x] Highly customizable (many config options, auto commands, highlights, and user commands).

&nbsp;

## ✅  Availability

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

## 📦  Swift Package Development

This plugin also supports Swift Packages, allowing you to build and test them, including test-related features like code coverage. However, note that executable packages are not supported; the package must be a library targeting an Apple platform.

Alternatively, to run and test your Swift Package on macOS or iOS, you can create a sample Xcode project in the root directory and add your package as a dependency.

[nvim-tree]: https://github.com/nvim-tree/nvim-tree.lua
[neo-tree]: https://github.com/nvim-neo-tree/neo-tree.nvim
[oil.nvim]: https://github.com/stevearc/oil.nvim
[nvim-dap]: https://github.com/mfussenegger/nvim-dap
[nvim-dap-ui]: https://github.com/rcarriga/nvim-dap-ui
[nvim-treesitter]: https://github.com/nvim-treesitter/nvim-treesitter
[nui.nvim]: https://github.com/MunifTanjim/nui.nvim
[lualine.nvim]: https://github.com/nvim-lualine/lualine.nvim
[swift-snapshot-testing]: https://github.com/pointfreeco/swift-snapshot-testing
[Quick]: https://github.com/Quick/Quick
[pymobiledevice3]: https://github.com/doronz88/pymobiledevice3
[Swift Testing]: https://developer.apple.com/xcode/swift-testing/
[Swift Macros]: https://docs.swift.org/swift-book/documentation/the-swift-programming-language/macros/