## ⏱️  Improve Build Time

**This feature is not merged yet! See [#202](https://github.com/wojciech-kulik/xcodebuild.nvim/pull/202).**

`xcodebuild` CLI tool is slower than Xcode. This section provides a workaround to improve the build time.

The issue is caused by the fact that `xcodebuild` tries to connect to the Apple
servers before building the project, which can take 20 seconds or more.
Usually, those requests are not necessary, but they slow down each build.

The workaround blocks `developerservices2.apple.com` domain when the `xcodebuild` tool is running by
modifying `/etc/hosts`.

> [!WARNING]
> Keep in mind that disabling access to `developerservices2.apple.com` for
> `xcodebuild` may cause some issues with the build process. It will disable
> things like registering devices, capabilities, and other network-related
> features. Therefore, it's best to use it when you are working just on the
> code and don't need updating project settings.

&nbsp;

You can apply this workaround in two ways:
1. Manual - by either editing manually `/etc/hosts` and adding `127.0.0.1 developerservices2.apple.com` or by blocking the `developerservices2.apple.com` domain in any network sniffer like Proxyman or Charles Proxy.
2. Automatic - more advanced integration that is supported by the plugin. The advantage of this approach is that the Apple
server will be blocked only when the `xcodebuild` command (triggered from Neovim) is running. 
However, it requires a passwordless `sudo` permission for the script.


&nbsp;

> [!CAUTION]
> Giving passwordless sudo access to that file, potentially opens a gate for malicious software
> that could modify the file and run some evil code using `root` account. The best way to protect
> that file is to create a local copy, change the owner to `root`, and give write permission only
> to `root`. The script below does that automatically.

&nbsp;

👉 Enable integration that automatically blocks Apple servers

Update your config with: 
```lua
integrations = {
  xcodebuild_offline = "~/Library/xcodebuild.nvim/xcodebuild_offline",
}
```

&nbsp;

👉 Run the following command to install & protect the script

```bash
DIR=~/Library/xcodebuild.nvim && \
  FILE="$DIR/xcodebuild_offline" && \
  ME="$(whoami)" && \
  mkdir -p "$DIR" && \
  curl -o "$FILE" https://gist.githubusercontent.com/wojciech-kulik/d781557dfda72621dedd7c3136db3ce8/raw/dd74630cce594e58003a110f5a2976759af77332/xcodebuild_offline.sh && \
  chmod 755 "$FILE" && \
  sudo chown root "$FILE" && \
  sudo bash -c "echo \"$ME ALL = (ALL) NOPASSWD: $FILE\" >> /etc/sudoers"
```

Here is the script that will be automatically installed by the command above:  
https://gist.github.com/wojciech-kulik/d781557dfda72621dedd7c3136db3ce8

&nbsp;

More details about this issue can be found here: [#201](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201#issuecomment-2423828065)
