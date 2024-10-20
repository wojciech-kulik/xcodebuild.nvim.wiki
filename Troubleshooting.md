> [!IMPORTANT]
> The first thing you should do is to check the output of `:checkhealth xcodebuild` and fix all issues.
>
> Run it from your project root directory.

&nbsp;

**Configuration**

Processing the project configuration is a very complex task that relies on parsing multiple crazy outputs
from `xcodebuild` commands. Those logs are a pure nightmare to work with. This process may not always work.

In case of any issues with, you can try manually providing the configuration file
`.nvim/xcodebuild/settings.json` in your root directory.

&nbsp;

**Sample settings.json file:**

```json
{
  "bundleId": "com.company.bundle-id",
  "show_coverage": false,
  "deviceName": "iPhone 15",
  "destination": "28B52DAA-BC2F-410B-A5BE-F485A3AFB0BC",
  "config": "Debug",
  "testPlan": "YourTestPlanName",
  "projectFile": "/path/to/project/App.xcodeproj",
  "scheme": "App",
  "platform": "iOS Simulator",
  "productName": "App",
  "projectCommand": "-workspace '/path/to/project/App.xcworkspace'",
  "xcodeproj": "/path/to/project/App.xcodeproj",
  "lastBuildTime": 10,
  "os": "17.2",
  "appPath": "/Users/YOU/Library/Developer/Xcode/DerivedData/App-abafsafasdfasdf/Build/Products/Debug/App.app"
}
```

- `platform` - check out `lua/xcodebuild/core/constants.lua` for available platforms
- `destination` - simulator ID
- `projectFile` / `projectCommand` - can be `xcodeproj` or `xcworkspace`, the main project file that you use
