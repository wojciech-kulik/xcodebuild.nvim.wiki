## ⏱️  Improve Build Time

`xcodebuild` CLI tool is slower than Xcode. This section provides a workaround to improve the build time.

The issue is caused by the fact that `xcodebuild` tries to connect to the Apple
servers before building the project, which can take 20 seconds or more.
Usually, those requests are not necessary, but they slow down each build.

The workaround blocks `developerservices2.apple.com` domain when the `xcodebuild` tool is running by
modifying `/etc/hosts`. Below you can find three ways to enable the workaround.

> [!WARNING]
> Keep in mind that disabling access to `developerservices2.apple.com` for
> `xcodebuild` may cause some issues with the build process. It will disable
> things like registering devices, capabilities, and other network-related
> features. Therefore, it's best to use it when you are working just on the
> code and don't need updating project settings.

&nbsp;

**1. Manual (script)**

Enable workaround:
```bash
sudo bash -c "echo '127.0.0.1 developerservices2.apple.com' >>/etc/hosts"
```

Disable workaround:
```bash
sudo sed -i '' '/developerservices2\.apple\.com/d' /etc/hosts
```

&nbsp;

**2. Manual (network sniffer)**

If you use some tool to sniff network traffic like Proxyman or Charles Proxy,
you can block requests to `https://developerservices2.apple.com/*` and
automatically return some error like 999 status code. It will prevent
`xcodebuild` from further calls.

&nbsp;

**3. Automatic (`xcodebuild.nvim` integration)**

In this approach the Apple server will be blocked only when the `xcodebuild`
command (triggered by the plugin) is running. However, it requires a passwordless
`sudo` permission for the script.

> [!CAUTION]
> Giving passwordless sudo access to that file, potentially opens a gate for malicious software
> that could modify the file and run some evil code using `root` account. The best way to protect
> that file is to create a local copy, change the owner to `root`, and give write permission only
> to `root`. The same must be applied to the parent directory. The script below automatically secures
> the file.

&nbsp;

👉 Enable integration that automatically blocks Apple servers

Update your config with:
```lua
integrations = {
  xcodebuild_offline = {
    enabled = true,
  },
}
```

&nbsp;

👉 Run the following command to install & protect the script

```bash
DEST="$HOME/Library/xcodebuild.nvim/xcodebuild_offline" && \
  SOURCE="$HOME/.local/share/nvim/lazy/xcodebuild.nvim/tools/xcodebuild_offline" && \
  ME="$(whoami)" && \
  sudo install -m 755 -o root -D "$SOURCE" "$DEST" && \
  sudo bash -c "echo \"$ME ALL = (ALL) NOPASSWD: $DEST\" >> /etc/sudoers"
```

&nbsp;

More details about this issue can be found here: [#201](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201#issuecomment-2423828065)
