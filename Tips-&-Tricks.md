## ⏱️  Improve Build Time

**This feature is not merged yet! See [#202](https://github.com/wojciech-kulik/xcodebuild.nvim/pull/202).**

`xcodebuild` CLI tool is slower than Xcode. This section provides a workaround to improve the build time.

The issue is caused by the fact that `xcodebuild` tries to connect to the Apple
servers before building the project, which can take 20 seconds or more.
Usually, those requests are not necessary, but they slow down each build.

The workaround blocks `developerservices2.apple.com` domain when the `xcodebuild` tool is running by
modifying `/etc/hosts`.

You can apply this workaround in two ways:
1. Manual - by either editing manually `/etc/hosts` and adding `127.0.0.1 developerservices2.apple.com` or by blocking the `developerservices2.apple.com` domain in any network sniffer like Proxyman or Charles Proxy.
2. Automatic - more advanced integration that is supported by the plugin. However, it requires a passwordless `sudo` permission 
for the script. If you choose this approach, you should make a copy of the script and protect it as described below.


&nbsp;

> [!WARNING]
> Keep in mind that disabling access to `developerservices2.apple.com` for
> `xcodebuild` may cause some issues with the build process. It will disable
> things like registering devices, capabilities, and other network-related
> features. Therefore, it's best to use it when you are working just on the
> code and don't need updating project settings.

> [!CAUTION]
> Giving passwordless sudo access to that file, potentially opens a gate for malicious software
> that could modify the file and run some evil code using `root` account. The best way to protect
> that file is to create a local copy, change the owner to `root`, and give write permission only
> to root. Below you will find instructions on how to do that.

&nbsp;

👉 Enable integration that automatically blocks Apple servers

Set `commands.run_xcodebuild_in_offline_mode` to `true` in the configuration.

&nbsp;

👉 Create a local copy of `xcodebuild_offline`

To protect the script from being modified by some malicious software, 
make a local copy of `~/.local/share/nvim/lazy/xcodebuild.nvim/tools/xcodebuild_offline`, 
and set the new path in the config `commands.xcodebuild_offline`.

Please remember that you will have to update this file manually if it
changes in the future.

&nbsp;

👉 Protecting the local copy

Now, you should limit modifications of that file to the root user only by setting:
```bash
chmod 755 /path/to/local/copy
sudo chown root /path/to/local/copy
```

&nbsp;

👉 Passwordless access to `xcodebuild_offline`

This workaround requires `sudo` to update the `/etc/hosts` file.
Make sure to use the command below, otherwise you may break your `sudo` command:

```bash
sudo visudo -f /etc/sudoers
```

Append this line, but first update the path and the username:

```bash
YOUR_USERNAME ALL = (ALL) NOPASSWD: /path/to/local/copy
```

&nbsp;

More details about this issue can be found here: [#201](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201#issuecomment-2423828065)
