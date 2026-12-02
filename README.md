# Vitreo releases

Installers and signed update files for Vitreo Browser.

A Windows web browser built on **WebKit**, with a frosted-glass UI.

- **Engine:** the real WebKit (the WinCairo port: `WebKit2.dll`, which includes WebCore, and `JavaScriptCore.dll`), driven through WebKit's C API (`WKView` / `WKPage`), the same API Apple's MiniBrowser uses. Web content runs out of process in `WebKitWebProcess.exe`, `WebKitNetworkProcess.exe` and `WebKitGPUProcess.exe`.
- **Shell:** C# / WPF on .NET 10. Each tab's native `WKView` window is embedded in the WPF layout with an `HwndHost`.
- **Glass:** Our patched version of WebKit with features not included in the main WebKit branch.

## Features

- Tabs: favicon or monogram, loading spinner, audio indicator with mute, middle-click to close, reopen closed tab, right-click menu (duplicate, close others, …)
- Tab groups:
  - name and colour-code sets of tabs: right-click a tab → *Add tab to new group* / *Add tab to group*, or *Menu → Add tab to new group*
  - a group's tabs stay together behind a coloured label; click the label to collapse the group to just its label, right-click it to rename, recolour, add a new tab, ungroup, close the group or move it to a new window
  - dragging a tab between two tabs of a group adds it; dragging it out removes it. Links opened from a grouped tab join its group
  - groups belong to a window and aren't kept after Glass closes
- Vertical tabs (*Menu → Vertical tabs*, Ctrl+Shift+, or the button left of the tabs):
  - tabs move into a sidebar on the left, and the title bar shows the page title
  - the sidebar can be narrowed to icons only
  - groups, dragging, tearing tabs off and merging work the same as with tabs on top
  - the choice applies to every window and is remembered
- Pinned tabs (right-click a tab → *Pin tab*):
  - a pinned tab shows just the site's icon. With tabs on top, pinned tabs sit together on a glass tray at the start of the strip. With vertical tabs, they're a grid of tiles at the top of the sidebar (one column when the sidebar is narrowed)
  - pinned tabs stay before the other tabs (drag them to reorder among themselves), never join a group, and are left alone by *Close other tabs*; Ctrl+W or middle-click closes one
  - they're kept between sessions, even with session restore off: Glass then starts with the pinned tabs and a new tab
- Sleeping tabs (since 1.19.71; Settings > System > Memory, "Put inactive tabs to sleep"):
  - a tab you haven't looked at for a while (30 minutes by default; 5, 15 or 30 minutes, 1, 2 or 4 hours, or never) is put to sleep: its page's process ends, giving back its memory, and the tab shows dimmed with its title and icon (screen readers hear "sleeping")
  - selecting it loads the page again at its last address, with its Back and Forward history
  - tabs stay awake while on screen (split view's second pane too), playing sound, using the camera or microphone, loading, in full screen, asking for a site permission, showing a security warning or a PDF, when pinned, and while a field you typed into still holds text you haven't sent (search boxes don't count)
  - on the test PC, putting four background tabs to sleep gave back about 1.5 GB
- Tab previews (*Settings → Appearance → Tabs and toolbar*, on by default):
  - resting the pointer on a tab (tabs on top, vertical or narrowed, pinned or not) shows a card beside it with the page's title, address and a small picture of the page. Tabs on screen show only the title and address, since their page is already in view
  - the other tabs show the picture taken when they were last on screen (a tab off screen has no size in Glass, so its page can't be painted then); a tab you haven't opened yet shows its title and address. A sleeping or not yet loaded tab isn't woken, and the card says that it loads when you open it
  - the card takes no focus or clicks. It goes away when the pointer leaves the tab, on any click, key or scroll, when the tab changes, and when the window moves or isn't the active one
  - the web process paints the picture when the tab goes off screen. Pictures are kept in Glass's memory only (at most 16 MB in all, never on disk) and dropped when the tab closes or loads another page, by *Clear browsing data*, and when previews are turned off. Glass's own pages and security warnings aren't pictured. Incognito windows show previews too, under the same rules
  - *Show memory use in tab previews* (off by default) adds the memory of the tab's web process (private bytes, refreshed every 2 seconds). Tabs of one site can share a process; the card then says so ("142 MB, shared with 2 other tabs"). What the shared graphics, network and browser processes hold isn't included, and a sleeping tab shows none
- Spaces (since 1.19.86), separate sets of tabs in one window, like rooms for work, home or a project:
  - with vertical tabs, a Space bar at the bottom of the sidebar has an icon per Space and +; with tabs on top, a Space button before the tabs (hidden while there's only one Space). The sidebar or strip gets a faint tint of the Space's colour
  - each Space has its own tabs, pinned tabs, groups and remembered tab; the Space editor sets its name, icon, colour and profile, and makes or deletes Spaces (deleting closes its tabs everywhere; Ctrl+Shift+T reopens them)
  - Alt+1…9 shows Space n (Alt+9 the last), Ctrl+Alt+Left/Right the previous or next one; a sideways touchpad swipe over the sidebar or Space button moves one Space; typing a Space's name in the address bar offers "Switch to Space"
  - move tabs with the tab menu's *Move to Space*, the group editor's *Move group to Space…*, or by dropping a tab on a Space's icon
  - closing a Space's last tab leaves a New Tab while there are two or more Spaces. A new window starts on the Space it came from. Incognito has no Spaces. Sessions keep every Space (`session.json` version 2; older Glass reads the Space that was on show)
- Profiles (since 1.19.86; *Settings → Profiles*, and each Space's editor):
  - a profile keeps its own cookies and site data, history, passwords, autofill, site permissions, bookmarks and download folder; each Space uses one, and several Spaces can share one. The first profile is the existing one, so nothing moves on upgrade
  - the address bar shows the profile's badge when it isn't the default; History, Passwords, Bookmarks and Downloads show the profile of the Space on show. Moving a tab to a Space with another profile reopens its page in that profile
  - other profiles' data lives in `%LOCALAPPDATA%\Vitreo\Profiles\<id>` (and their bookmarks in `OneDrive\Vitreo\Profiles\<id>`); deleting a profile deletes that data. All profiles share one network process, so connections and TLS sessions aren't separated
- Mini player and audio controller (since 1.19.86; *Settings → Appearance → Mini player*, on by default):
  - leave a tab playing a video with its sound on (another tab, or another Space) and the video carries on in a small window that stays on top at the bottom right of the screen. Resize it from its edges, move it by its bar; the bar has play/pause, mute, *Back to the tab* and close (which pauses the video and puts it back). Showing the tab again brings the page back. Muted tabs and silent previews never open it
  - the tab's own page moves into the window (the engine has no picture-in-picture on Windows) and a page style pins the playing video to fill it; it's removed when the page goes back. The style can't reach a video inside an embedded player from another site, so such a page shows whole, scaled down
  - leave a tab playing sound without a video and a small controller (title, play/pause, mute, ✕) appears at the end of the tab strip, or at the bottom of the sidebar with vertical tabs
  - the site information popup has a *Mini player* switch per site (that site's videos then get the controller), and the tab menu has *Open in mini player*
- Tab search (Ctrl+Shift+A, the search button beside the tabs or in the sidebar, or *Menu → Search tabs*):
  - a card over the page lists every open tab in every window (normal windows and Incognito windows are never mixed), most recently used first
  - type to narrow it by title or address, ↑/↓ to choose, Enter to switch (to another window too), Ctrl+Delete or the ✕ to close a tab
- Split view:
  - shows two tabs side by side in one window, with a draggable divider
  - turn it on with the toolbar button or Ctrl+Shift+S, or right-click a tab → *Open in split view*
  - click into a pane to make it the one the toolbar drives
  - a tab that was asleep, or restored and not loaded yet, loads when it is opened beside the current one (since 1.19.84; before, that pane stayed blank)
  - or drag a tab from the strip onto the left or right part of the page: a highlighted zone shows where it goes, and dropping opens it on that side, next to the current tab (since 1.19.72; dropping on the middle of the page, or outside the window, still moves the tab to a new window)
- Peek, a preview of a link without opening a tab:
  - Alt+click a link, or right-click it → *Peek Link*. The page grows out of the link into a Glass card over the dimmed tab, with its title, site and loading progress in the card's header
  - **Open as a tab** puts it in a tab next to the current one, in the same group. **Open in split view** puts it beside the current tab. Either way the page moves over as it is, without reloading
  - Esc, Ctrl+W, the close button, or a click outside the card closes it. Switching tabs or minimizing closes it too. Links clicked inside a Peek stay in the Peek
  - visits in a Peek go to history, except in Incognito. Turn Alt+click off in *Settings → Appearance → Tabs and toolbar*. The context-menu item stays available
- Multiple windows:
  - Ctrl+N opens a new window
  - drag a tab down out of the strip to tear it into its own window; drag it onto another window's tabs to merge it back
  - dragging the only tab moves the window, and dropping it on another window's strip merges it
  - right-click → *Move to new window*
- Incognito windows (Ctrl+Shift+N):
  - an in-memory WebKit data store, shared by all Incognito windows and discarded when the last one closes
  - nothing is remembered: no history (visits, titles or address-bar suggestions), no session restore, and PDFs opened in Incognito are deleted from disk when the window closes
  - a distinct darker look with an *Incognito* badge
  - links from other apps and restarts never open in or reopen Incognito tabs
- Address bar: URL or search, formatted URL display, security glyph, zoom indicator. Pasted text loses its line breaks (a URL split across lines is joined) and is never inline-completed, so pasting a URL and pressing Enter opens that URL. Its right-click menu (also Shift+F10 or the menu key) has *Paste and go*
- Text boxes everywhere in Glass have Glass's own right-click menu (undo, cut, copy, paste, delete, select all)
- Safari-style buttons beside the address bar:
  - **+** opens a new tab
  - **Share** offers *Share…* (the Windows share sheet: Nearby Sharing, Phone Link, Mail, installed apps, QR code), *Copy link* and *Email link*
- `target=_blank` and `window.open` open new tabs
- Find in page with match count
- Downloads (saved to your Downloads folder, or the folder chosen in *Settings → General*): a flyout while downloading, and the Downloads window (Ctrl+J or *Menu → Downloads*):
  - progress with size, speed and time left; search; *Open*, *Show in folder*, *Remove from list*, *Clear finished*, *Open folder*
  - **Pause** and **Resume** (also in the flyout, and *Pause all* / *Resume all*), **Cancel** (deletes the partial file), and **Retry** for failed or canceled downloads
  - how resuming works: this WebKit build can stop a download but has no way to continue one, so Glass continues it itself — an HTTP request for the bytes after what's on disk (Range), sent with the site's cookies read from WebKit's cookie jar (so downloads that need you signed in still resume). If the server can't continue, the file is downloaded again from the start. WebKit deletes its partial file when stopped, so Glass keeps the bytes with a hard link first (on drives without hard links, such as FAT32/exFAT USB sticks, a resume starts over)
  - the list is kept in `%LOCALAPPDATA%\Vitreo\downloads.json`; downloads cut off by closing Glass come back paused. Incognito downloads are never saved to the list, and resume without cookies
  - download safety: see [Safety](#safety)
- Glass dialogs for `alert` / `confirm` / `prompt`; native file picker for `<input type=file>`
- New-tab page with widgets (see [New-tab widgets](#new-tab-widgets)): a digital or analog clock, weather with a 5-day forecast, a stock tracker and news headlines
- Custom error pages (rendered by WebKit); crash recovery page. A load cancelled by a newer one (WebKit's error 302 on Windows) shows no error page, which would otherwise replace the newer page
- Address-bar autocomplete:
  - typing a site you've used before completes it inline (`you` → `youtube.com/`)
  - a dropdown suggests matching history, bookmarks and a web search
  - ↑/↓ selects, Enter goes, Tab accepts the completion, Esc cancels, Shift+Delete forgets a history entry
  - history stays on this PC and is erased by *Clear browsing data* or the History window (below)
- History (Ctrl+H or *Menu → History*): every visit, newest first and grouped by day, with the time, favicon, title and site.
  - search titles and addresses; filter to Today, Yesterday, the last 7 days, the last 4 weeks or older
  - open visits (Enter or double-click; right-click for current tab, new window, Incognito window or copy link)
  - delete selected visits (Del), *More from this site* to see one site, *Delete all from this site* (including subdomains), or *Clear history…* for the last hour, 24 hours, 7 days, 4 weeks or all time
  - deleting a page's last visit also stops it being suggested in the address bar
  - stored only on this PC (`%LOCALAPPDATA%\Vitreo\history.json` and `history-visits.json`), never synced; visits are kept for 90 days. Incognito windows record nothing
- First-run setup: on first launch, a short wizard tours Glass's key features (tab groups, the new-tab page, split view, reading mode, PDF tools, factual reputation) with screenshots, then offers to import bookmarks from Chrome, Edge and Firefox (see [Importing from other browsers](#importing-from-other-browsers)); reopen it any time from *Menu → Import bookmarks…*
- Bookmarks: ☆ in the address bar with an inline editor, a bookmarks bar with folder menus and overflow, and a Bookmark Manager with a folder tree, search, drag-and-drop, edit/move/delete, and HTML import/export compatible with Chrome, Edge and Firefox
  - right-click a bookmark or folder on the bar or in its folder menus (or press the menu key / Shift+F10 on one) for the same actions as in the Bookmark Manager. In a folder menu it opens over the folder, which stays open until you pick an action: open in a new or the current tab, copy link, edit or rename, move to another folder, delete, and add a bookmark or folder beside it
  - tags: give a bookmark tags (separated by commas) in the bookmark popup or the Edit dialog. The Bookmark Manager lists the tags in use under the folders; choosing one shows its bookmarks from every folder. Type `#tag` in the manager's search box to narrow by tag, and the address bar finds bookmarks by their tags too. The manager's *Filter* menu shows bookmarks added in the last 7 or 30 days, duplicates (the same address saved more than once) or bookmarks without tags, alone or with a tag or search. HTML export and import keep tags (the `TAGS` attribute Firefox uses)
- What's New: the first time Glass runs after an update, a short tour shows the key new features since the version that last ran, with screenshots. It appears once (not on a new install, which gets the first-run setup instead); the version is remembered in settings.json (`LastSeenVersion`)
- Password manager (see [Passwords](#passwords)): autofill, save/update prompts, and CSV import from Apple Passwords, Chrome, Edge, Firefox or Bitwarden
- Passkeys and security keys (since 1.19.75): sites can create and sign in with passkeys (Web Authentication). Glass hands each request to Windows' own WebAuthn API (`webauthn.dll`, Windows 10 1903 or later), as Chrome, Edge and Firefox do on Windows, so Windows shows its dialogs: Windows Hello (PIN, face or fingerprint), a phone (QR code) or a USB/NFC security key, and passkeys are kept by Windows (*Settings › Accounts › Passkeys*), not by Glass. Glass checks each request itself: a secure page, and a site asking for its own domain (or one it lists as related). Incognito windows tell Windows they're private. Not supported: passkeys offered in a sign-in field's autofill (Windows has no API for it) and digital credentials (identity documents). If a page gives up on a request (for example when its sign-in form times out), the page is answered at once, but Windows keeps its dialog until it is closed. `glass-webauthn-windows.patch`; `GLASS_WEBAUTHN_LOG=<file>` logs each request's steps (never credentials or names)
  - the largeBlob and prf extensions (since 1.19.84) go to Windows and their results back to the page: reading and writing a passkey's stored data, and the secrets prf derives. Apple's sign-in (iCloud, apple.com) needs both, and showed "Your browser needs to be updated" without them. Windows offers largeBlob from WebAuthn API 5 and prf from 4 (Windows 11); `PublicKeyCredential.getClientCapabilities()` says which are there
  - over Remote Desktop, Windows passes every passkey request to the Remote Desktop client, which may offer only API 1: then no extension is possible, in any browser. A phone (QR code) needs Bluetooth on the PC; without it Windows shows "Something went wrong" when the site's passkey isn't on the PC itself
- Session restore: windows, tabs and tab groups (names, colours, collapsed state), the selected tab and window positions reopen when Glass starts. Tabs other than the selected one load the first time you open them. Incognito windows are never saved. Turn it off in *Settings → General*
- Save page as… (Ctrl+S, the menu, or right-click the page): a self-contained single `.html` file with images, stylesheets and fonts embedded (opens offline in any browser), the original HTML only, or plain text
- Print… (Ctrl+P, the menu, or right-click the page). Choose *Microsoft Print to PDF* to save a PDF. This WebKit build can't render pages for printing, so Glass prints the page as it looks on screen: print-only page styles aren't applied, text prints as an image, and very long pages stop after 40 screens
- Focus View (Ctrl+Shift+F, *Menu → Focus View*, or *Settings → Appearance*): the tabs, toolbar and bookmarks bar ease away and leave only the page, in its rounded card on the window's glass. Unlike full screen, the window keeps its size, place and frame, so it works at any window size
  - move the pointer to the window's top edge for the tabs and toolbar, or with vertical tabs to the left edge for the sidebar. They go away again a moment after the pointer leaves, unless a menu is open or you're typing in the address bar
  - Ctrl+L, Ctrl+T and F6 bring back the address bar. All other shortcuts work as usual
  - the choice applies to every window and is remembered. Reduced motion (Windows animation settings) switches it without the animation
- Full screen (F11 or *Menu → Full screen*): the page fills the whole monitor, taskbar included. Move the pointer to the top edge, or press Ctrl+L, to bring back the tabs and toolbar
- Page full screen (the Fullscreen API, e.g. a video player's full-screen button): the tab fills the monitor with no tabs or toolbar, even in split view. Esc, F11, switching tabs or navigating away ends it. If the window was already in F11 full screen, it stays there afterwards
- Links and images: right-click → *Open Link in New Tab* opens it in the background next to the current tab (in the same tab group), and *Open Link in New Window* opens a separate window. Images have the same two items
- Site information: click the lock at the start of the address bar for a card showing whether the connection is secure and the site's certificate: who it's issued to and by, validity dates, the names it covers, key, TLS version and cipher, SHA-256 fingerprint and the certificate path. *Show certificate* opens Windows' certificate viewer. This WebKit build doesn't pass certificates to the browser, so when the card opens Glass does its own TLS handshake with the same server to read it (only the handshake; nothing else is sent), checked against Windows' trusted roots
- Reading mode (F9, the button in the address bar, or right-click the page): the article without clutter, with text size, serif or sans, and light, sepia or dark themes (remembered). Esc closes it
- Vitreo Guard (see [Vitreo Guard](#vitreo-guard)): ad blocking and element hiding with EasyList, video ads blocked with an *Ad blocked by Vitreo Guard* notice (YouTube's skipped, Twitch's covered), tracker blocking with Glass's list and EasyPrivacy (updated automatically), a per-page shield and a dashboard, third-party cookie blocking, Intelligent Tracking Prevention, a pop-up blocker, and clearing site data on exit
- Factual reputation (see [Factual reputation](#factual-reputation)): a badge in the address bar shows a news site's political lean and factual-reporting rating, and social posts that link to rated outlets get badges. On by default
- PDF viewer and editor (see [PDFs](#pdfs)): PDFs open in Glass. Highlight, draw, add text, rotate or delete pages, then save a copy or print. Open local files with Ctrl+O
- Safety (see [Safety](#safety)): warnings before phishing and malware sites, certificate-error pages, download checks with Windows security and your antivirus, and a sign-in dialog for sites that ask for a user name and password
- Site permissions (see [Site permissions](#site-permissions)): sites ask before using your location, camera or microphone, or showing notifications
- Autofill for addresses and payment cards (see [Addresses and payment cards](#addresses-and-payment-cards))
- Settings (Ctrl+, or *Menu → Settings*): see [Settings](#settings)
- Accessibility (see [Accessibility](#accessibility)): screen-reader names, keyboard access, Windows contrast themes, reduced motion, default zoom and minimum text size
- Web Inspector (F12, Menu → Web Inspector, or right-click → Inspect Element) in its own window. WebKit's default docks it inside the page's parent window, under the page view, which Glass's view host keeps at full size, so Glass moves it out whenever it's docked (its dock buttons included). The window opens centred on Glass's window, on its monitor, and comes to the front when asked for again (`glass-inspector-window.patch`); Glass gives it a dark title bar, a Mica backdrop behind its content and a title. Page zoom, clear browsing data. Native menus (the page's right-click menu) use Windows' dark style
- Open-source notices: *Settings → About Glass → Open-source notices* (`Assets/Pages/notices.html`)
- Persistent profile (cookies, storage, cache) in `%LOCALAPPDATA%\Vitreo\WebKit`

| Shortcut | Action |
|---|---|
| Ctrl+T / Ctrl+W / Ctrl+Shift+T | New / close / reopen tab |
| Alt+F4 | Close window |
| Ctrl+N / Ctrl+Shift+N | New window / new Incognito window |
| Ctrl+Shift+S | Split view on/off |
| Ctrl+Shift+, | Vertical tabs on/off |
| Ctrl+Tab, Ctrl+1…9 | Switch tabs |
| Ctrl+L, Alt+D | Focus address bar |
| F6 | Switch between the address bar and the page |
| Alt+F, Alt+E | Menu |
| Ctrl+, | Settings |
| Alt+←/→, F5, Esc | Back/forward, reload, stop |
| Ctrl+F, Ctrl+J, Ctrl+H, F12 | Find, Downloads window, History, Web Inspector |
| Ctrl+S, Ctrl+P, Ctrl+O | Save page as, print, open file |
| F9 | Reading mode |
| Alt+click a link | Peek (Esc closes) |
| F11 | Full screen |
| Ctrl+Shift+F | Focus View on/off |
| Ctrl+Shift+A | Search tabs |
| Ctrl + / − / 0, Ctrl+M | Zoom, mute tab |
| Ctrl+D, Ctrl+Shift+B, Ctrl+Shift+O | Bookmark page, toggle bookmarks bar, Bookmark Manager |

## Updates

Since 1.19.88, Glass updates itself (`src/Glass/Update/Updater.cs`; *Settings › About Glass › Updates*).

- **Checking:** 60 seconds after start and then once a day, Glass fetches `update.json` and `update.json.sig` from the latest release of `venem0us/vitreo-releases` on GitHub. The request is a plain HTTPS GET with `User-Agent: Vitreo/<version>`: no cookies, no id, nothing from the profile, and not through WebKit. *Check for updates automatically* turns it off; *Check now* works either way.
- **Trust:** the installer isn't code-signed, so `update.json` is: ECDSA P-256 over its exact bytes, checked against the public key compiled into Glass (`Update/UpdateKey.cs`). Glass then accepts only a newer version, a download from `github.com/venem0us/vitreo-releases/releases/download/`, under 300 MB, and checks the installer's size and SHA-256 after downloading and again just before running it. Anything else is logged and ignored.
- **Downloading:** in the background to `%LOCALAPPDATA%\Vitreo\Updates`, resuming with Range requests after a restart or a lost connection.
- **Installing:** only when you choose *Restart to update* (the bar under the toolbar, or Settings). Glass saves the session, starts the installer silently in the scope it's installed in (`/CURRENTUSER`, or `/ALLUSERS` with Windows' admin prompt), and exits; the installer waits for it (`/WAITPID`), then starts Glass again with the session (`/RELAUNCH`). With Incognito windows open, Glass asks first: they close. If the installer doesn't finish, the old Glass keeps working and says so with the log (`Updates\install-<version>.log`); it tries once more, then waits for the next release.
- **`update.json`:** `version`, `published`, `url`, `size`, `sha256`, `notes` (the page the bar's *What's new* opens before restarting: an https address, by default the release's GitHub page; without one the button is hidden), `minimumVersion` (older Glass can't take this update automatically and says so) and `critical` (the bar comes back every 4 hours instead of next start).
- **Releasing:** `tools\new-update-key.ps1` makes the key pair once (the private key encrypted with DPAPI for your Windows account; `-Backup` / `-Restore` for an offline, password-protected copy). After `build.ps1 -Installer`, `tools\sign-release.ps1 -Installer <setup> -Key <key>` writes `update.json` and its signature, with `notes` pointing at the release's own page (`-NotesUrl <https address>` for another, `-NotesUrl none` for no button). `tools\release-notes.ps1 -Version <version>` drafts that page's post from the release's What's New slides (`artifacts\release-<version>\notes.md`), so the post people read before updating and the slides they see after say the same thing. Upload the three files to a release tagged `v<version>` with that post (`gh release create … --notes-file`). A build without a key in `UpdateKey.cs` doesn't update itself (build.ps1 warns).
- **Testing:** `build.ps1 -UpdateTest -Version 1.19.88.1` builds Glass that trusts only the test key (`new-update-key.ps1 -Test`, kept out of Git) and also takes installers from this PC; `GLASS_UPDATE_URL` points any build at another feed (still signature-checked). Test installers are named `…-updatetest.exe`: never publish them.
- **From Glass to Vitreo (1.19.88):** the installer installs over Glass (same AppId and folder), deletes `Glass.exe` and the Glass shortcuts, and keeps the `GlassHTML` registration so the default-browser choice survives. On its first start Vitreo renames `%LOCALAPPDATA%\Glass` to `%LOCALAPPDATA%\Vitreo` (`AppPaths.MoveLegacyData`, logged to `data-move.log`; if a file is held open nothing moves and the next start tries again) and copies `<OneDrive>\Glass` bookmarks to `<OneDrive>\Vitreo`, leaving the old file for PCs still on Glass. A taskbar pin of `Glass.exe` can't be carried over.

## Problem reports

Since 1.19.88, crashes are recorded on the PC and reported only by the user (`src/Glass/Update/CrashReports.cs`, `ReportProblemWindow.cs`).

- **What's recorded:** in `%LOCALAPPDATA%\Vitreo\Crashes` (the newest 10, none older than 30 days):
  - small dumps (threads, thread state and modules, no heap) when a page's, the network or the graphics process crashes (the engine writes them to `GLASS_CRASH_DIR`, `glass-crash-dumps-all-processes.patch`), and when Vitreo.exe itself has an exception nothing caught or a native crash on a thread .NET doesn't handle;
  - an *unclean exit* record when Glass didn't close normally last time and left no dump;
  - beside each, a record (`.json`): Glass and engine versions, Windows, the graphics card and driver, the settings that change engine paths. A crashed page's address is kept there too (never for Incognito), but goes into a report only if ticked.
- **Reporting:** *Menu › Report a problem…*, *Report this* on a crashed page, or the offer after Vitreo closed unexpectedly. The window lists the crashes, asks what you were doing, and shows every file that goes in. *Create report* writes `Vitreo-report-<version>-<time>.zip` to the Desktop and *Write an e-mail* starts one to errors@getvitreo.com (`CrashReports.ReportAddress`) with the zip attached, through the mail program's Simple MAPI (classic Outlook, Thunderbird; `Update/MapiMail.cs`). Without one (new Outlook, the Mail app, webmail) a `mailto:` e-mail can't carry it, so the e-mail asks for the file and Explorer opens with it selected. Nothing is sent from Vitreo.
- **Reading reports:** `tools\triage-crash.ps1 <zip>` unpacks it into a new folder, reads each dump with `cdb.exe` and local symbols only, prints the stack and a signature, and counts repeats in `artifacts\crash-reports\index.csv`. `tools\archive-symbols.ps1 -EngineBin <engine build>\bin` keeps each staged engine's PDBs in `E:\webkit\symbols\<WebKit2 hash>` for that.

## Bookmarks and OneDrive

Bookmarks are stored in one JSON file:

- **With OneDrive:** `<OneDrive>\Vitreo\Bookmarks.json`, so they roam to every PC signed in to the same OneDrive. OneDrive is detected from the sync client's `OneDrive` / `OneDriveConsumer` / `OneDriveCommercial` environment variables, then from its registry accounts.
- **Without OneDrive:** `%LOCALAPPDATA%\Vitreo\Bookmarks.json`.
- When OneDrive is set up later, an existing local file is moved into OneDrive on the next start. The old copy is kept as `Bookmarks.migrated-to-onedrive.json`.

Saves are debounced and atomic (write-then-rename), so OneDrive never uploads a half-written file. Glass also watches the file, so changes synced down from another PC appear immediately. The Bookmark Manager title bar shows where bookmarks are stored; click it to reveal the file.

Tags are saved in the same file (since 1.19.73). Glass versions before 1.19.73 ignore them and drop them when they save, so update Glass on every PC that shares the file.

### Importing from other browsers

The first-run wizard, also at *Menu → Import bookmarks…*, finds every profile of the browsers below and shows how many bookmarks each has. Nothing needs to be exported first, and the other browsers' files are only read, never changed.

- **Google Chrome** and **Microsoft Edge**, including their Beta, Dev and Canary editions, and **Chromium**:
  - Glass reads every profile under `%LOCALAPPDATA%`.
  - It reads both `Bookmarks` and `AccountBookmarks`. Chrome uses `AccountBookmarks` when you're signed in without sync and bookmarks are saved to your Google Account.
  - Profile names come from `Local State`.
  - A profile with no bookmarks is still listed, as *No bookmarks in this profile*.
- **Firefox**: each profile listed in `profiles.ini`. Glass copies `places.sqlite` and its write-ahead log to a temporary folder, reads it with Windows' built-in SQLite (`winsqlite3.dll`), then deletes the copy. This works while Firefox is running.

Where imported bookmarks go:

- If Glass's bookmarks bar is empty, the first browser's toolbar goes straight onto it.
- Everything else goes into *Other bookmarks › From Chrome* (or *From Edge*, *From Firefox*; with the profile name when a browser has several profiles).
- Pages already bookmarked in Glass, or brought in by an earlier browser in the same import, are skipped. Importing Chrome and Edge with the same synced bookmarks doesn't create duplicates, and running the import again adds nothing new.
- Only web and file links are imported. Bookmarklets (`javascript:`), Firefox smart folders (`place:`) and separators are left out.

If a browser isn't found, `%LOCALAPPDATA%\Vitreo\import.log` lists every folder the import checked and what it found there. It records paths and counts only, never bookmark contents.

Per-PC preferences, such as bookmarks-bar visibility, stay local in `%LOCALAPPDATA%\Vitreo\settings.json`.

Storage and import/export tests:

```bash
dotnet run --project tests/Glass.BookmarkTests -- html-roundtrip
```

Other scenarios: `onedrive-save`, `onedrive-reload`, `migrate`, `lazy-folder`, `history-suggest`, `passwords`, `browser-import`, `newtab-data`, `tab-groups`, `session`, `page-saver`, `protections`, `reputation`, `history-visits`, `downloads`, `filter-lists`, `pdf-edit`, `threat-lists`, `permissions`, `autofill-data` and `search-engines`. `filter-lists` checks the Adblock Plus syntax on hand-written rules, then parses the real EasyList and EasyPrivacy and checks well-known ad and tracker addresses are blocked and ordinary ones aren't. `downloads` runs a small local HTTP server to test resuming (Range, a server that ignores it, pausing mid-transfer, a dropped connection, errors) and reads a real WebKit cookie-jar file. `pdf-edit` renders the edited PDFs with Windows' PDF engine and checks the pixels where the annotations should be. `newtab-live` is a manual check that needs the network: it fetches every built-in news feed and parses it. The import test builds fake Chrome, Edge and Firefox profiles in a temporary folder and never reads your real browsers. These point `%OneDrive%` at a temporary folder, so they never touch your real OneDrive.

## Passwords

Glass has its own password manager. Saved logins live only on this PC:

- **Storage:** `%LOCALAPPDATA%\Vitreo\passwords.dat`, encrypted with Windows DPAPI for your Windows account. Other accounts, and other PCs, can't decrypt it. If the file can't be decrypted (for example, it was copied from another PC), it is kept aside and a fresh list starts.
- **Autofill:** focusing a login field on a site with saved logins shows a picker under the field. A saved login is offered on the same host and its subdomains, never from https down to http, and only on the same port. The page itself never sees saved passwords until you pick one.
- **Saving:** after you sign in, a *Save password?* prompt appears by the key icon. It offers *Update password* when the username is already saved with a different password, and *Never* turns prompts off for that site.
- **Incognito** never offers to save and doesn't record use.
- **Password Manager** (*Menu → Passwords*): search, add, edit, delete, copy and reveal. When Windows Hello (PIN, face or fingerprint) is set up, reveal, copy and edit require it, with a 5-minute grace period. Copied passwords are cleared from the clipboard after 30 seconds.
- **Import CSV…** reads exports from:
  - Apple Passwords / iCloud Keychain (*Passwords app → File → Export*, or iCloud for Windows)
  - Chrome and Edge
  - Firefox
  - Bitwarden

  Rows without a website or password (app and Wi-Fi passwords) are skipped. Afterwards Glass offers to delete the plain-text CSV.

Glass doesn't sync with iCloud Keychain directly; Apple offers no API for that on Windows. To bring over new passwords later, export from Apple Passwords again and re-import. Logins already saved are recognized, and changed passwords are updated.

The Password Manager needs Windows 10 2004 or later.

## Vitreo Guard

Glass's ad, tracker, cookie and pop-up blocking (called Protections before 1.19.72; the settings and statistics carried over). The shield in the address bar shows how many trackers and ad sources Glass blocked on the current page. Click it to see which ones, to *Allow* one that a site needs, or to turn Vitreo Guard off for the whole site with the switch at the top (for a site that doesn't work properly; nothing is blocked or hidden there until it's turned back on). The panel closes with Esc, and when the tab goes to another page. *Menu → Vitreo Guard* opens the dashboard:

- **Statistics:** blocked tracker requests over the last 7 days and all time, a breakdown by kind, the most-blocked trackers, and how many sites tried to track you.
- **Settings:**
  - block trackers (Glass's tracker list and EasyPrivacy)
  - block ads (EasyList)
  - hide ad spaces (EasyList element hiding)
  - block third-party cookies
  - Intelligent Tracking Prevention (WebKit's own)
  - block pop-ups that pages open without a click
  - clear cookies and site data when Glass closes

- **Filter lists:** EasyList and EasyPrivacy, with their rule counts and dates, *Update automatically* (every 4 days, from easylist.to) and *Update now*.

What's blocked:

- **Glass's tracker list:** about 170 advertising, analytics, social, fingerprinting and cryptomining domains (`Assets/Protections/trackers.json`). A tracker company's own site isn't blocked while you visit it.
- **EasyList** (ads) and **EasyPrivacy** (tracking): about 108,000 network rules and 24,000 element-hiding rules in Adblock Plus syntax. A copy ships with Glass (`Assets/FilterLists`), and newer versions are downloaded to `%LOCALAPPDATA%\Vitreo\FilterLists` every 4 days (only when they've changed, and only if the download is really that list). Supported:
  - network rules: `||domain^`, wildcards `*`, separators `^`, `|` anchors and `/regex/`, with `$third-party` / `$first-party`, request types (`script`, `image`, `stylesheet`, `xmlhttprequest`, `subdocument`, `ping`, `media`, `font`, `websocket`, `object`, `other`), `domain=` (including `~` exclusions and `example.*` site families) and `match-case`
  - `@@` exceptions, including page-wide `$document`, `$elemhide` and `$generichide`
  - element hiding: generic `##` / `###` rules, site-specific rules, site families, `#@#` exceptions, and `#?#` rules that only use `:-abp-has` (they become CSS `:has`)
  - skipped, because a page script can't do them: pop-up rules, redirects and rewrites, `$csp`, `$removeparam`, scriptlets (`#$#`, `##+js`) and other procedural filters
- EasyList and EasyPrivacy are made by the EasyList authors (https://easylist.to) and used under CC BY-SA 3.0.

## Factual reputation

On a rated news site, a small badge appears in the address bar. The dot's colour is the site's factual-reporting rating, and the letters are its political lean:

| Badge | Lean |
|---|---|
| L / LL | Left / Lean Left |
| C | Center |
| LR / R | Lean Right / Right |

Click the badge for a card with the lean on a left-to-right scale, a factual-reporting meter (Very High to Very Low), and where the rating comes from.

- **Social posts:** on X, Bluesky, Threads, Facebook, YouTube and Reddit, posts and videos from rated outlets and commentators, and posts that link to rated sites, get a small badge. Turn this off with *Badges on social posts* in the card.
- **On or off:** *Settings → Factual reputation* turns the whole feature on or off. It's on by default. *Turn off factual reputation* in the card does the same.
- **Data:** about 260 outlets and 24 commentators, bundled in `Assets/Reputation/ratings.json` and `people.json`. Lookups happen on this PC, and nothing is sent anywhere. Subdomains match their site, so `edition.cnn.com` is rated as `cnn.com`.
- Ratings are approximations modeled on widely cited public media-rating sources, for general guidance only. Edit the JSON files to change or add ratings.

This is built from the Factual Reputation Chrome extension. The address-bar badge replaces the extension's bar at the top of the page, and the social badge scripts run unchanged.

## Safety

- **Dangerous sites:** before a page loads, Glass checks its address against malware-filter's lists of malware sites (from abuse.ch URLhaus) and phishing sites (from OpenPhish, PhishTank and IPThreat). A listed site gets a red *Dangerous site ahead* or *Deceptive site ahead* page instead. *Back to safety* goes back; *Details → Continue* opens the site for this session only, and the address bar marks it as dangerous. The lists are downloaded to `%LOCALAPPDATA%\Vitreo\ThreatLists` and refreshed every 12 hours. Checks happen on this PC, and no address you visit is sent anywhere. Turn warnings off in *Settings → Privacy & security*.
- **Downloads:** each finished download goes through Windows' attachment checks (the same as Edge and Outlook). This marks the file as downloaded from the internet (Mark of the Web, so SmartScreen and Office Protected View apply), runs your antivirus on it, and honours Windows security policy. A file the antivirus removes or policy blocks shows as *Blocked* in Downloads. Downloads from listed malware sites are stopped before they start. Opening a program, script or installer from Downloads asks first.
- **Certificate errors:** an expired, self-signed, wrong-host or otherwise untrusted certificate gets an amber *Your connection isn't private* page with the problem and the certificate's details. *Continue* accepts that site's certificate until Glass closes, and the address bar and site card show *Not secure*.
- **Sign-in dialogs:** sites and proxies that ask for a user name and password (HTTP Basic, Digest, NTLM, Negotiate) get a Glass dialog. It warns on unencrypted connections, fills in a login saved in Glass Passwords, and can save the one you type. Sites asking for a client certificate continue without one.

## Site permissions

Sites ask before using your location, camera or microphone, or showing notifications. A prompt appears under the site icon at the start of the address bar:

- **Allow** and **Block** are remembered for the site. Closing the prompt answers "no" this time only. The site icon's card lists the site's permissions, each with *Allow / Block / Ask next time*, and *Settings → Site permissions* lists every site.
- **Location** comes from Windows' location service. If location is off for apps in Windows, the site gets an error.
- **Notifications** appear as Glass toasts in the corner of the screen while Glass is open. Clicking one goes to the site's tab. A site that asks as soon as it loads, before you've clicked or typed on it, is turned down by WebKit itself.
- **Incognito:** answers are kept in memory and forgotten when the last Incognito window closes. Sites you blocked in a normal window stay blocked, and notifications are always blocked.
- **Camera and microphone:** sites on https (or `localhost`) can ask; camera and microphone are remembered separately. While a page uses them, its tab shows a red camera or microphone icon (also in the background, on pinned tabs and in tab search) and the address bar a red *Camera* / *Microphone* / *Camera and microphone* pill. Clicking the tab's icon stops at once; the pill offers *Stop* (the site can ask again) and *Block for this site*. A frame from another site may ask only if the page allows it (`allow="camera; microphone"`). Glass uses the first camera and microphone Windows lists (no device choice yet), and Windows can turn them off for apps (*Settings → Privacy & security → Camera / Microphone*). Screen sharing (`getDisplayMedia`) isn't offered.
- **Video calls (since 1.19.81):** sites can make calls with WebRTC (tested with Jitsi Meet and Google Meet, including turning the camera off and on). Video is sent as VP8 (VP9, H.264 and AV1 aren't offered for sending yet); audio is Opus. Recording a call or a camera in the page (`MediaRecorder`) isn't available, and screen sharing isn't offered. A camera that works only through the older DirectShow interface can't be opened; its track ends instead of staying black.
- Answers are stored in `%LOCALAPPDATA%\Vitreo\permissions.json`.

## Addresses and payment cards

- **Saving:** when you submit a form with an address, or a card number on an https page, Glass offers *Save address?* or *Save card?*. It offers *Update* when it recognizes a saved address (the same street and postal code) or card with new details. Card security codes (CVC) are never saved. Incognito never offers to save.
- **Filling:** clicking a name, address or card field shows your saved entries under it. Down arrow moves into the list, and Enter picks an entry. Glass fills only the visible fields of that form, never overwrites what you typed, and picks the right option in drop-down lists (states, countries, expiry months). Cards are offered only on https pages, and Windows Hello confirms it's you first.
- **Recognizing fields:** the `autocomplete` attribute first (`given-name`, `postal-code`, `cc-number`, …), then the field's name, label and placeholder. A form needs at least two address fields (or three contact fields) to be offered addresses, and forms with a password field are left to the password manager.
- **Managing:** *Settings → Passwords & autofill* lists saved addresses and cards with *Add*, *Edit* and *Delete*, and switches to turn each kind off. Showing or editing a card requires Windows Hello.
- **Storage:** `%LOCALAPPDATA%\Vitreo\autofill.dat`, encrypted with Windows DPAPI like passwords.

## Settings

*Settings* (Ctrl+, or *Menu → Settings*) gathers Glass's options:

- **General:** continue where you left off, search engine (Google, Bing, DuckDuckGo, Brave Search, Startpage or Ecosia, used by the address bar and the new tab page), default browser (opens Windows Settings at Glass), downloads folder
- **Appearance:** theme (since 1.19.74: Windows' setting, Light or Dark; on Windows' setting Glass follows *Settings › Personalization › Colors › Choose your app mode* live; new installs start on Windows' setting, while an update from an earlier Glass stays Dark, as Glass looked before), vertical tabs, narrow sidebar, tab previews (and the memory use in them), Focus View, bookmarks bar, Peek, new-tab widgets
  - the theme covers every Glass window, menu, popup and dialog, the native menus, and Glass's own pages (New Tab, error pages, the PDF viewer, notices). Pages are told the theme as `prefers-color-scheme` (as Chrome and Edge do), so sites with a dark design show it in the dark theme. Incognito windows, the Incognito start page and the security warning pages stay dark in both themes. Colours live in `Themes/Dark.xaml` and `Themes/Light.xaml` (the same keys; `Controls/Theme.cs` swaps them). `glass-dark-appearance.patch` makes the engine keep the theme for a page's later web processes (another site, a crash, a sleeping tab woken), which otherwise started light again
- **Privacy & security:** dangerous-site warnings (with the lists' status), a link to Vitreo Guard, history and *Clear browsing data*
- **Site permissions:** every site's location, camera, microphone and notification answers
- **Passwords & autofill:** passwords, addresses and payment cards
- **Accessibility:** default page zoom, minimum text size, text smoothing (since 1.19.72: Windows' setting, ClearType or grayscale; page text follows Windows' ClearType setting by default, with subpixel smoothing wherever it lands on an opaque background, and grayscale in canvases and on see-through layers), smooth scrolling (since 1.19.72: the mouse wheel and the keyboard scroll pages smoothly instead of jumping; on by default, off while Windows' *Show animations* is off), the Windows settings Glass follows, keyboard shortcuts
- **Factual reputation**, **System** (hardware acceleration, proxy, sleeping tabs) and **About Glass** (version, engine, profile folders, open-source notices)

## Accessibility

- **Screen readers:** toolbar buttons, tabs, tab groups, downloads, bookmarks-bar chips, popups and dialogs have names that Narrator and other screen readers read out, and names that change (Reload/Stop, Bookmark/Edit bookmark) are kept current. Web page content isn't exposed to screen readers: the WinCairo WebKit build doesn't connect pages to Windows UI Automation. Reading mode (F9) is the best way to read articles with large text.
- **Keyboard:** Tab and Shift+Tab move through the toolbar (with a visible focus ring), F6 switches between the address bar and the page, Alt+F or Alt+E opens the menu, and Down arrow moves into autofill suggestions. Clicking a toolbar button with the mouse gives focus back to the page. In a page, Tab and Shift+Tab move through its links, fields and buttons, as in Chrome and Edge (since 1.19.87; before, Tab left the page for the tab strip and links were never Tab stops). After the page's last element, one Tab focuses nothing and the next starts again at the first.
- **Windows settings:** with a contrast theme on, Glass uses the theme's colours for text, borders and highlights, without transparency. With *Animation effects* off, Glass doesn't animate. With *Transparency effects* off, windows are solid. These are read when Glass starts.
- **Text and zoom:** *Settings → Accessibility* sets the zoom new pages open at (Ctrl+0 returns to it) and a minimum text size for all pages.

## PDFs

PDFs open in Glass's viewer instead of downloading. The address bar keeps showing the PDF's own address.

- **Rendering:** pages are drawn by Windows' built-in PDF engine (`Windows.Data.Pdf`).
- **Annotations:** *Highlight* (drag a box), *Draw*, *Add text* (click where it goes) and *Erase*, each with a choice of colours.
- **Pages:** rotate or delete the current page. Ctrl+Z undoes.
- **Saving:** *Save* writes a new PDF with your changes drawn into the pages, so every PDF reader shows them. Glass does this with [PDFsharp](https://www.pdfsharp.net/) (MIT licence). The original file isn't changed.
- **Other actions:** print, or download the original PDF unchanged.
- **Limitations:** password-protected PDFs and form filling aren't supported yet.

## New-tab widgets

The new-tab page shows widgets around the clock and search box. On windows narrower than 1180 px they move below the shortcuts. *Customize* (top right) chooses the clock style, switches widgets on or off, and sets temperature units and the news source.

| Widget | What it shows | Data source |
|---|---|---|
| Clock | Digital or analog (with seconds hand); optional 24-hour time | Your PC's clock |
| Weather | Current conditions, feels-like, humidity, wind, and a 5-day forecast. Click the place name to change it; search by city or ZIP/postal code. Units follow the country (°F in the US) unless you pick °F or °C. | [Open-Meteo](https://open-meteo.com/) (no key; CC BY 4.0). US ZIP codes are looked up with [Zippopotam.us](https://zippopotam.us/), because Open-Meteo knows only a few ZIPs per town. |
| Stocks | Price, today's change and an intraday sparkline for up to 12 symbols: stocks, ETFs, funds, indexes (`^GSPC`), currencies (`EURUSD=X`), crypto (`BTC-USD`). Add with **+**: type a company or fund name or a ticker and pick from the suggestions (↑/↓ and Enter work), or press Enter to add exactly what you typed. Remove with **×**. Refreshes every minute. | Yahoo Finance's public chart and symbol-search endpoints; prices may be delayed |
| News | The latest 10 headlines, refreshed every 10 minutes | Your choice of BBC News (World, the default; US & Canada; or Top stories), The Christian Science Monitor, or The Hill. AllSides' media-bias ratings rate all three outlets as Center. |

Privacy:

- Widget settings are stored in `settings.json` on this PC.
- The weather and ZIP services receive only the place or ZIP you searched for and its coordinates. The stock search receives only what you type in the add box. Glass doesn't detect your location.
- Hidden widgets make no requests.
- Incognito windows use their own new-tab page without widgets.

## Audio, video and Media Source Extensions

Glass plays audio and video through GStreamer, using an experimental Windows GStreamer port of WebKit. That includes Media Source Extensions (MSE), which YouTube, Twitch and most streaming players need.

- **Formats:** H.264, HEVC, AV1, VP8 and VP9 video; AAC, Opus, Vorbis, FLAC and MP3 audio; in MP4, WebM and Ogg. Decoding is done in software (FFmpeg, dav1d, libvpx), and frames are drawn in software.
- **What ships:** a playback and camera/microphone subset of GStreamer 1.28.7 (the official MSVC build), 40 plugins and 41 libraries (about 51 MB), in `<Glass>\gstreamer`.
- **Plugins:** containers (MP4, Matroska/WebM, Ogg, WAV), parsers, software decoders (libav, dav1d, vpx, opus, vorbis, flac, mpg123), conversion, resampling, volume, scaletempo (speed changes), subtitle tracks inside files (since 1.19.85: `gstsubparse` reads them, `gstsubenc`'s WebVTT encoder feeds WebKit's text combiner; without them a video carrying WebVTT in MP4, as Reddit's do, fails to load) and Windows audio output (WASAPI, DirectSound), plus a silent sink for PCs without audio, and (since 1.19.8) the Direct3D 12 and Direct3D 11 video decoders (`gstd3d12`, `gstd3d11` with `gstd3d12-1.0`, `gstd3d11-1.0`, `gstd3dshader-1.0`, `gstdxva-1.0`, `gstcodecs-1.0`). Vendor decoders (NVIDIA, Intel, AMD), Media Foundation, encoders, streaming and network plugins, and WebRTC are left out.
- **Hardware video decoding (1.19.8; on by default since 1.19.12):** *Settings → System → Hardware video decoding*.

## Rendering and known limitations

- **GPU compositing by default (since 1.19.48).** Pages are drawn and composited on the graphics card, through ANGLE (Direct3D 11) in WebKit's GPU process. It used to be off: on real graphics cards, pages in an embedded view could stay stale-size, see-through or blank after resizing or switching tabs. Those were ANGLE presenting a resized window's first frame into its old buffers, and Glass's own window redraw covering a page's frame when it was shown again; 1.19.45-1.19.47 fixed both. Software compositing, which paints through the view's own window, is still available in *Settings → System → Hardware acceleration* (Glass restarts and reopens your tabs). The old saved setting is ignored, so this applies to existing installs too.
- **Media Source Extensions are experimental.** See [Audio, video and Media Source Extensions](#audio-video-and-media-source-extensions).
