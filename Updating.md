Lintel finds and downloads new versions by itself, then waits for you to restart.

## When Lintel checks

Lintel checks GitHub 10 seconds after it starts, then once a day while it stays open. Time
asleep counts towards the day. The check sends nothing about you or your files.

- **If a check fails,** for example offline, Lintel tries again after 10 minutes, up to 6 times,
  then waits a day.
- **When it finds a new version,** it downloads it at once, then stops checking until you next
  start Lintel.

## Install an update

When an update is ready, a bar at the top of every window says, for example, "Lintel 0.2.3 is
ready to install." **Later** hides the bar until you next start Lintel. The status bar shows
**Update ready: restart** until you update.

1. Choose **Restart now** in the bar, or **Update ready: restart**.
2. For each document with unsaved changes, in every window, choose **Save** or **Don't Save**.
   **Cancel** stops: Lintel keeps running and the update stays ready.
3. On Linux, enter your password when asked. Installing the new `.deb` or `.rpm` package needs
   administrator rights.
4. Wait while each window shows **Installing update…**. You cannot edit.
5. Lintel opens in the new version, with the same windows and tabs.

A file you open from your file manager during the install opens once Lintel restarts.

If a window stops responding, Lintel asks whether to install anyway, which may lose that
window's unsaved changes. **Install Anyway** goes on. Escape cancels on Windows and Linux, and
Enter installs on Windows.

> **Warning:** do not quit Lintel, log out or shut down during the install. On macOS this can stop
> it part way. If Lintel then does not open, [update by hand](#update-by-hand).

## Settings > Updates

![Settings, Updates section](images/settings-updates.png)

- **Version:** the version you are running.
- **Check for updates automatically:** turns the 10-second and daily checks on or off. On by
  default.
- **Check now:** checks at once, even with automatic checks off. The result shows below, such
  as "Lintel is up to date." and the time.
- **Restart now:** appears when an update is ready, and works like the bar's button. It needs a
  document window open.

## Updates are signed

Lintel installs only updates signed with its own update key. Otherwise, **Settings > Updates**
says the signature is not valid. This key is separate from Apple and Microsoft signing: see the
[code signing policy](https://github.com/robgaskell/lintel/blob/main/CODE_SIGNING_POLICY.md).

## If an update fails

- **"Could not check for updates"** or **"Could not download the update"**, under **Check
  now**: check your connection, then choose **Check now** again.
- **"Could not install the update"**, in a message window: the update stays ready, so choose
  **Update ready: restart** again.

If it still fails, update by hand.

## Update by hand

1. Download the installer for your system from the newest release on the
   [Releases page](https://github.com/robgaskell/lintel/releases).
2. Quit Lintel.
3. Install it as you first did: see the
   [install steps in the README](https://github.com/robgaskell/lintel#install).

The [changelog](https://github.com/robgaskell/lintel/blob/main/CHANGELOG.md) lists what
changed. The [known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md)
list update problems, such as file types on Windows after an uninstall.
