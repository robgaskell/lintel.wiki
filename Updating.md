Lintel updates itself. It finds and downloads a new version in the background, then waits
for you to choose when to restart.

## When Lintel checks

Lintel checks GitHub for a new version:

- 10 seconds after it starts;
- then once a day while it stays open.

The daily check goes by the clock, so time your computer spends asleep counts towards the
day. If a check fails, for example because you are offline, Lintel tries again after 10
minutes, up to 6 times. After that it waits a day.

When Lintel finds a new version, it downloads it straight away. Once an update has
downloaded, Lintel stops checking until you next start it.

The check sends nothing about you or your files.

## When an update is ready

When the download finishes, Lintel tells you in two places:

- a bar at the top of every window: "Lintel 0.2.3 is ready to install.", with the buttons
  **Later** and **Restart now** (the version number is the new one);
- a link in the status bar: **Update ready: restart**.

**Later** hides the bar in every window until you next start Lintel. The status bar link
stays, so you can still update at any time.

## Install an update

1. Choose **Restart now** in the update bar, or **Update ready: restart** in the status bar.
2. If any document has unsaved changes, Lintel asks about each one, in every window:
   - **Save** saves it and goes on;
   - **Don't Save** goes on without saving it;
   - **Cancel** stops the update. Lintel keeps running and the update stays ready.
3. On Linux, enter your password when your system asks for it. See
   [Linux: your password](#linux-your-password).
4. Wait while Lintel installs the update. Each window shows **Installing update…** and you
   cannot edit until it finishes.
5. Lintel opens again in the new version, with the same windows and tabs.

If you open a file from your file manager while the update installs, it opens once Lintel
has restarted.

If a Lintel window stops responding, Lintel asks: "A Lintel window is not responding.
Install the update anyway? Unsaved changes in it may be lost." Choose **Install Anyway** to
go on. On Windows and Linux, Escape or closing the prompt cancels. On Windows, Enter
presses **Install Anyway**, and on Linux it may do the same.

Do not quit Lintel, log out or shut down while an update installs. On macOS this can stop
the install part way. If Lintel then does not open, download it again (see
[Update by hand](#update-by-hand)).

### Linux: your password

On Linux, an update installs a new `.deb` or `.rpm` package. This needs administrator
rights, so your system asks for your password before the update installs.

## Settings > Updates

![Settings, Updates section](images/settings-updates.png)

To open Settings, choose **Lintel > Settings…** on macOS or **File > Settings…** on Windows
and Linux. Then choose **Updates**.

- **Version** shows the version of Lintel you are running.
- **Check for updates automatically** turns the 10-second and daily checks on or off. It is
  on unless you turn it off.
- **Check now** checks at once, even when automatic checks are off. The line below it shows
  the result, such as "Lintel is up to date." with the time of the last check, or
  "Downloading Lintel 0.2.3…".
- **Restart now** appears when an update is ready. It does the same as **Restart now** in
  the update bar.

If no document window is open, **Restart now** in Settings says: "Open a document window,
then try again."

## Updates are signed

Every update is signed with Lintel's own update key. Lintel installs an update only if its
signature checks out. If the signature is not valid, the update does not install, and
**Settings > Updates** shows an error that says the update's signature is not valid.

This is separate from Apple and Microsoft signing. See the
[code signing policy](https://github.com/robgaskell/lintel/blob/main/CODE_SIGNING_POLICY.md).

## If an update fails

Lintel shows what went wrong under **Check now** in **Settings > Updates**. The message
starts with one of these:

- "Could not check for updates": the check did not work, for example because you are
  offline. Check your connection, then choose **Check now**.
- "Could not download the update": the download stopped. Choose **Check now** to try again.
- "Could not install the update": Lintel shows this in a message window, not in Settings.
  The update stays ready, so you can choose **Update ready: restart** again.

If an update still fails, download Lintel again and install it by hand.

## Update by hand

1. Go to the [Releases page](https://github.com/robgaskell/lintel/releases).
2. Download the installer for your system from the newest release.
3. Quit Lintel.
4. Install the new version the same way you first installed Lintel. The steps for each
   system are in the [README](https://github.com/robgaskell/lintel#install).

To see what changed in each version, read the
[changelog](https://github.com/robgaskell/lintel/blob/main/CHANGELOG.md).

## Known issues

Some update problems are known, such as file types on Windows after an uninstall. See the
[known issues](https://github.com/robgaskell/lintel/blob/main/docs/known-issues.md).
