## ⏱️  Improve Build Time

`xcodebuild` CLI tool is slower than Xcode. This sections provides a workaround to improve the build time.

The issue is caused by the fact that `xcodebuild` tries to connect to the Apple
servers before building the project, which can take 20 seconds or more.
Usually, those requests are not necessary, but they slow down each build.

This module provides a workaround by mapping Apple servers to localhost in the
`/etc/hosts` file during the build. It is a temporary solution and should be
used with caution.

To enable this workaround, set `commands.run_xcodebuild_in_offline_mode`
to `true` in the configuration.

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
> that file is to create a local copy, change the owner to `root` and give write permission only
> to root. Below you will find instructions on how to do that.

&nbsp;

👉 Passwordless access to `xcodebuild_offline`

This workaround requires `sudo` to update the `/etc/hosts` file.
Make sure to use the command below, otherwise you may break your `sudo` command:

```bash
sudo visudo -f /etc/sudoers
```

Append this line, but first update the path and the username:

```bash
YOUR_USERNAME ALL = (ALL) NOPASSWD: /Users/YOUR_USERNAME/.local/share/nvim/lazy/xcodebuild.nvim/tools/xcodebuild_offline
```

&nbsp;

👉 Creating a local copy of `xcodebuild_offline`

If you don't want to configure the passwordless permission to the file
that could be changed in the future, you can make a local copy of this
script, set your local path in the config `commands.xcodebuild_offline`,
and update `/etc/sudoers` accordingly.

Please remember that you will have to update this file manually if it
changes in the future.

&nbsp;

👉 Protecting the local copy

If you want even more protection, you can limit modifications of that file to the root user only by setting:
```bash
chmod 755 /path/to/local/copy
sudo chown root /path/to/local/copy
```

However, don't do it with the original file, because lazy might not be able to update the plugin then.

&nbsp;

More details about this issue can be found here: [#201](https://github.com/wojciech-kulik/xcodebuild.nvim/issues/201#issuecomment-2423828065)
