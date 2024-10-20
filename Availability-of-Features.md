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

📦  SPM Development

This plugin supports only applications. However, if you develop Swift Package for one of
supported platforms, you can easily use this plugin by creating a sample iOS/macOS project in your root
directory and by adding your package as a dependency.