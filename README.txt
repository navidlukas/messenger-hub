MESSENGER HUB  v0.35 (WhatsApp, Telegram, Messenger, Google Messages, Slack, LinkedIn, custom websites)
=============================================================

INSTALL (easiest)
  Download MessengerHub-Setup.exe from the Releases page and run it.
  Windows SmartScreen shows one "unrecognized app" warning on the installer
  (the app is not code-signed): click "More info" then "Run anyway". After that
  the app and all future updates run with no warning. It installs per-user
  (no admin) and makes a Start Menu shortcut. Uninstalling asks whether to also delete
  your accounts and settings (the data folder); choose No to keep them for a reinstall.

BUILD INSTEAD (optional, from source)
  1. Install the .NET SDK: https://dotnet.microsoft.com/download
  2. Double-click build.bat
  3. The finished app appears in: dist\MessengerHub

USING IT
  - Left sidebar: one round icon per account, showing the messenger's own site icon
    (the one on its browser tab). Hover an icon to see the account's name.
    Until the icon is saved the first time, a colored circle with a letter shows instead
    (W=WhatsApp, T=Telegram, M=Messenger, G=Google Messages, S=Slack, L=LinkedIn, C=custom website).
  - Drag an icon up or down to change the order.
  - Click "+" and choose WhatsApp, Telegram, Messenger, Google Messages, Slack, LinkedIn or Custom... to add an account.
    After you log in, it is named automatically: phone number for WhatsApp and
    Telegram, profile name for Messenger. Names you choose yourself are never changed.
    Adding the same account twice is blocked: if a newly added WhatsApp/Telegram/Messenger
    logs in as one you already have, the duplicate is removed automatically.
  - Right-click an icon for:
      Silent (no sound)       - the account makes no sound while in the background
      Rename / Reload / Remove
    The same options are in the top menu under "Account" (for the selected account).
  - Notifications are handled by each messenger itself (native pop-ups with preview); turn an
    individual one on/off from its own notification settings or the gear on its pop-up.
    A "Block" chosen on that gear is kept after restarting. Telegram pop-ups are shown too.
  - Menu > Silent (also on the tray right-click) mutes ALL accounts at once; turn it off
    to restore each account's own setting. It mutes sound only; the red dot still shows. The tray icon shows a crescent-moon badge while on.
  - Downloads: you are asked where to save each file.
  - Secure DNS: every account looks up websites over encrypted DNS (DNS over HTTPS), strict mode,
    never plain DNS. The app times Cloudflare, Ali DNS, Google, Control D, AdGuard, NextDNS,
    Mullvad and DNS4EU once a day in the background and uses all eight, fastest first (the
    others are backups),
    from the next start. Help > About shows the order.
  - Ad/tracker blocking is always on: every account uses the browser engine's built-in
    tracking prevention (blocks tracker and ad-network domains; not in-feed sponsored posts).
  - The tray icon shows a red dot (top-right) whenever any account has an unread message.
    Slack shows no unread badge (its unread state can't be read reliably); its pop-ups still work.
  - The X button hides the app to the system tray. Tray icon > right-click > Exit to quit.
  - Saving RAM/CPU: background accounts use low-memory mode, compact their memory every
    10 minutes, and videos/GIFs only play when you click them. When the app is hidden or
    minimized, it also runs in Windows efficiency mode.
  - Cache stays bounded on its own: every account's media cache is limited to 200 MB.
    If the PC has been idle for 10 minutes, or the app has been minimized or in the tray
    for 10 minutes, an account over the limit has its cache cleared and its page reloaded.
    On exit, any account over the limit has its cache cleared. Logins are always kept.
    Nothing to configure.
  - Custom websites: "Custom..." in the + menu adds any website as a tile. Each custom
    tile has a small address bar (back, forward, address). Hide or show it from the
    tile's right-click menu. A site hosted under its own subdomain (for example
    name.github.io or name.vercel.app) is treated as its own site, separate from others.
    A custom site must ask before using your microphone, camera or clipboard (the messengers
    are allowed automatically).
  - Menu > Clear cache...  deletes cached media but KEEPS your logins.
  - If the browser engine inside the app ever stops (all tiles go blank), it is started again
    automatically and every account reloads, without asking for the password.
  - If a tile ever fails to start, it is retried automatically and the reason is written to
    data\startup.log (kept under 100 KB). Right-click > Reload also restarts a blank tile.
  - Menu > Reset Messenger Hub...  removes all accounts and settings (back to defaults).
    It asks first, and the password screen's "Forgot? Reset" asks you to type RESET.

AUTOMATIC UPDATES
  - The app checks for a new version about once a week, in the background. If one is
    found it downloads quietly (into data\update) while you keep working - no pop-ups.
    Every download is checked against the SHA-256 checksum published with that release;
    a file that doesn't match is discarded.
  - The new version is installed only when you quit (tray > Exit), or the next time you
    start the app. Your accounts, logins and settings in data\ are never touched.
  - To update on demand, use Menu > Check for updates... It checks right away and, if a
    new version is ready, offers to restart and apply it immediately.
  - If an install ever fails it rolls back to the current version automatically. A log
    is kept at data\update\update.log.
  - Updates come from this app's own GitHub releases; nothing else is sent anywhere.
  - NOTE: automatic updating starts working from v0.8 onward. To move from an older
    build to v0.8, download it once from the Releases page and unzip over your folder
    (keep your data\ folder). After that, updates are hands-off.

PASSWORD & MOVING TO ANOTHER PC
  - First run asks you to set a password (at least 8 characters). You enter it each time you START the app
    (not when reopening from the tray). There is NO recovery: if you forget it, the
    only option is Reset, which wipes all accounts and starts fresh.
  - While the app is closed, your account logins (cookies, Local Storage, IndexedDB)
    are encrypted with that password. Someone who copies your folder cannot open your
    accounts without the password. Chat media in the browser cache is NOT encrypted:
    it is cleared when an account's cache is over 200 MB, and you can clear it any time
    from Menu > Clear cache.
  - Because of this you can copy the whole folder to another PC and it just works:
    logins (including Facebook) survive the move once you enter your password.
  - Protection applies only while the app is CLOSED. While it is running (including in
    the tray), the logins are unlocked on disk.

  IMPORTANT: test with ONE throwaway account first before trusting it with all of them.

PORTABLE
  Copy the whole "MessengerHub" folder anywhere (USB stick, another PC).
  Everything is kept inside it:

    MessengerHub\
      MessengerHub.exe + DLL files
      data\
        WebView2\     <- logins, cookies, cache (one profile per account)
        icons\        <- saved site icons for the sidebar
        settings.ini  <- accounts, names, options, window size/position
                         (settings.ini.bak = automatic backup of the previous version)
        security.dat  <- password check + encryption key (safe to copy; useless without your password)
        webview.key   <- portable cookie key, so Facebook stays logged in after a move
        update\       <- temporary space used by the auto-updater (safe to delete)

  Close the app completely (tray > Exit) before copying the folder.

NOTES
  - Facebook Messenger opens facebook.com/messages (Meta closed messenger.com in 2026).

REQUIREMENTS
  Windows 10 or 11 (64-bit) with the Microsoft Edge WebView2 Runtime
  (already included in Windows 11 and most Windows 10 PCs).
  Don't put the folder in "Program Files" (the app must be able to write next to itself).
