# Release notes

## 2.6

- **Edit a server's files in your Mac apps.** Double-click a file on the server and it opens in an app on your Mac; every
  time you save, Leli uploads your changes. If the file has changed on the server in the meantime, Leli asks first: keep
  both, replace it or don't upload.
- **Permissions, in plain words.** Choose Permissions… in a file's right-click menu, then tick boxes or type a number such
  as 744. What does this mean? explains what the file's owner, its group and everyone else can do with it, with their real
  names. For a folder, you can include everything inside.
- **Resume after a lost connection.** An interrupted transfer keeps what it already copied. Click Resume and it goes on from
  there. This works until you close the files panel.
- **From one server to another.** Click This Mac above the left side and choose a second server, then copy between the two.
  The files pass through your Mac without being saved there.
- **A new home for downloads.** Leli's downloads and updates are now at
  [gl.tst.wtf/thomas/leli-releases](https://gl.tst.wtf/thomas/leli-releases). Leli looks there by itself from this version on.
- **Fix: −273 °C on virtual machines.** A virtual machine often has no temperature sensor. Leli now says so instead of showing
  an impossible temperature.

## 2.5

- **Files on your servers.** Choose Open SFTP in a server's right-click menu, or press ⌥⌘F, and its files open beside the
  terminal or in a tab. Your Mac is on the left and the server on the right: drag files and folders across, or use the arrows
  between them. Dragging from and to the Finder works too, and you choose the folder your Mac's side starts in. Make
  folders, rename and delete; Leli always asks before it deletes, because servers have no Bin. If a name is already taken,
  you choose: replace it, keep both or skip.
- **Fast with many files.** Leli copies many files at once and shows how far it is: files done, speed and time left. The list of
  transfers stays until you clear it. A log shows every file with its time, size, speed and any problem; search it or save it.
- **It uses the login you already have.** Files travel over ssh (SFTP) with the host's own keys, jump hosts and Tailscale
  route, and nothing is installed on the server. If ssh needs a password, it asks in a tab, and Leli doesn't store it.

## 2.4

- **SSH tunnels you can see.** Window › SSH Tunnels (⌥⌘T) draws your tunnel: your Mac, the server and the service. Reach
  a database or admin page only the server can reach, share something from your Mac, or browse through the server. Leli
  saves your tunnels, and one click starts them. They run in the background; a tab appears only when ssh asks for
  something or a tunnel fails.
- **Find Services.** Leli lists what's running on your server, Docker containers included. Click one, and the tunnel is
  filled in, with a free port on your Mac that no other tunnel uses. It works with Linux and Mac servers, looks only when
  you click, and changes nothing there.
- **Web links that start their tunnel.** Save a tunnel's page as a web link, and opening the link starts the tunnel first
  and then shows the page. The link's details show whether the page comes through the tunnel.
- **See which AI agent needs you.** Claude Code and other programs that report their status get a mark on their tab and
  beside their host: working, waiting for you, done or failed. Leli can notify you when one starts to wait, and ⌥⌘J takes
  you to it. In Claude Code this needs version 2.1.295 or later. Inside tmux it needs tmux 3.9, which isn't out yet.
- **Double-click marks the whole string.** `user@host`, `nginx:1.27` and `--name=value` are each marked in one go, also
  inside tmux. To leave the double-click to tmux or another program, hold Option, or turn it off in Settings ›
  Terminal.

## 2.3

- **Run a snippet from anywhere.** Press ⇧⌘P, or right-click in the terminal and choose Run Snippet…, and search all
  your snippets. Return runs one, ⌥Return only types it. The details panel now shows just your starred snippets, with
  the search one click away.
- **Snippets are scripts now.** Write several lines in one text field, and Leli runs them together and shows whether
  they worked. Snippets that press keys or wait for a prompt still work as before.
- **Server Setup.** Mark the snippets you run once per server, and the details panel lists them for each host: done,
  failed or still to run. Tick several to run them in a row; Leli stops at the first error.
- **The right snippet for the right system.** Say whether a snippet is for Mac, Linux or Windows. Leli hides those for
  another system and checks the server before it runs one.
- **Write with AI, if you like.** Say what a snippet should do, and an AI writes the script for you to read, change and
  save. Choose the service in Settings › AI: Claude, OpenAI, a model on your own Mac with Ollama or LM Studio, or
  another compatible address, with your own key. It's off until you choose one, and nothing it writes runs by itself.
- **More in the terminal's right-click menu.** Copy Public Key to Host is there too, and local tabs get the tmux entries
  when tmux is installed on your Mac. If a key is already on the server, Leli says so and copies nothing.
- **Paste with the middle mouse button.** Turn it on in Settings › Terminal. As with right-click paste, several lines
  ask first.
- **One login per site.** Web links to the same site now share one saved login, so you see one entry instead of several.
  If you saved two different ones, Leli asks which to use.
- **Fix: copying a key when you have many keys.** With many keys in an agent such as 1Password, a server could hang up
  with "Too many authentication failures" before it asked for your password, and the key was never copied. That works
  now, a failed copy tells you why, and Leli explains this message when it stops you from logging in.
- **Fix: a green area that stayed over the terminal** when you dragged files across the window.

## 2.2

- **Nerd Stats.** A new page in Statistics (⌥⌘S) looks at your SSH connections the scientific way: their half-life,
  your rhythm around the clock, how many nines your connections reach, which host you'll probably open next, and your
  output measured in punch cards. Every chart says how to read it. Leli works all of it out on your Mac from the
  statistics it already had and records nothing new.
- **Stay signed in with one click.** On a saved web link's page, click the key in the toolbar and tick Keep Me Signed
  In. You stay signed in after Leli quits, for every link to that site, and you don't need a saved login. Until now
  this was only in Edit Web Link.
- **Fix: programs in the terminal follow light and dark.** When your Mac switched, a program that picks its
  own colors, such as Neovim, could keep the old ones until you resized the window. Leli now tells programs about the
  switch, so they can follow right away. Inside tmux this needs tmux 3.6 or later.

## 2.1

- **VNC screens in a tab.** Choose Settings › Screens › Open VNC hosts in: Leli, in a tab, and a VNC host opens beside
  your terminals instead of in Screen Sharing. Copy and paste work both ways, and if the connection drops, Reconnect
  brings it back, through its SSH tunnel if it has one. Leli asks for the screen's password at every connection and
  never stores it. Screen Sharing stays the default.
- **Web links over Tailscale.** Like your servers, a web link can now connect directly, directly and then through
  Tailscale, or only through Tailscale: Edit Web Link › Connect. The page keeps its address, so its certificate, your
  sign-in and a saved login keep working away from home. The page's toolbar shows when it came via Tailscale.
- **A second address for Tailscale.** If a page has a better address in your tailnet, such as
  `https://nas.your-tailnet.ts.net`, enter it in the same place. It stays one entry in the sidebar, and a saved login
  counts for both addresses.
- **New Web Link is easier to find.** The + in the toolbar now opens a menu with New Host and New Web Link. ⌘N still
  opens New Host directly.
- **Thank you to everyone Leli builds on.** Settings › About › Acknowledgements now lists the people and projects, what
  each one is for, and its license.
- **Fix: reloading a page that couldn't be opened** now asks for the page again.
- **Fix: an empty terminal after splitting the window.** The session that was already open could disappear until you
  clicked its tab.

## 2.0

- **Settings you already know your way around.** The Settings window now looks and works like macOS System Settings:
  pages in a sidebar, one topic per page, back and forward in the title bar. All your settings keep their values.
- **Search in Settings.** Type what you're looking for, such as "right-click" or "font", and Leli shows the page and the
  setting on it.
- **Your numbers have their own page.** Sessions, time connected and streak are now under Statistics & Data, next to
  the folder where Leli keeps its files.

Some settings have a new place: opening and sorting hosts are under Hosts & Sidebar, keyboard, mouse and scrollback
under Terminal, links and accepted certificates under Web Links, ssh:// links under SSH, and updates under Software
Update.

## 1.9.9

- **VNC and RDP hosts.** Save a machine's screen next to your servers: New Host, then Type. A double-click opens it in
  Screen Sharing (VNC) or Windows App (RDP), or in another app you choose in Settings › General › Screens. If the
  machine is only reachable through one of your servers, choose that server as its SSH tunnel: Leli opens the tunnel in
  a tab, then the screen, and closing the tab closes the tunnel. The app that shows the screen asks for the password;
  Leli passes on only the address and user name.
- **Sort the sidebar by hand.** Right-click a folder and choose Sort › By Hand, or use Settings › General › Sidebar.
  Then drag hosts, web links and folders where you want them, also straight into a place in another folder. The Hosts
  menu follows. By Name stays the default.
- **Copy a public key to a server from the sidebar.** Right-click a host and choose Copy Public Key to Host, or use
  the details panel. The server asks for its password in a new tab, and from then on you log in with the key.
- **Fold arrows are easier to see** in the sidebar and the details panel, above all in dark mode.
- **Fix: copying a key without its private half.** Copying a public key whose private key isn't on this Mac (it may be
  on a hardware key or in a password manager) stopped with an error.
- **Fix: reachability after an edit.** Changing a host's address now checks the new address right away instead of
  showing the old result.

## 1.9.8

- **Accepted certificates are remembered.** When a page's certificate isn't trusted by your Mac (self-signed
  routers, NAS, server management boards, a hypervisor's own certificate) and you choose Continue Anyway, Leli now
  remembers that exact certificate for that server. The page opens without asking after a restart. If the server
  later shows a different certificate, Leli asks again and tells you it changed, with the date you accepted the
  earlier one. The question shows the certificate's name and fingerprint. Settings › General › Accepted
  certificates lists them, and Forget lets you be asked again.
- **Fix: one question at a time after a restart.** When several restored web pages needed an answer (a
  certificate, a sign-in, a page's alert), they all asked at once and the dialogs piled up. Now they ask one after
  another, and a page in a tab behind asks only when you bring its tab to the front. Cancel is also no longer asked
  twice.

## 1.9.7

- **Fix: a clean screen after a dropped connection.** When the connection dropped while a full-screen program was
  running on the server (an editor, a monitor, a chat tool), its last screen stayed behind, and resizing the window
  or moving it to another display cut it into pieces. Leli now returns to the normal screen when a session ends, so
  the text reflows as it should. ssh's own last messages, such as why the connection closed, are shown again above
  the "Disconnected" line.
- **Fix: a new theme shows at once.** Changing a terminal's theme sometimes only showed after you resized the
  window or moved the split. The terminal now repaints right away.

## 1.9.6

- **Light and dark mode.** Settings › Appearance › Appearance sets Leli to System, Light or Dark. System follows
  your Mac as it switches between light and dark. With "Match the appearance" on, terminals use a light theme in
  light mode and a dark theme in dark mode, and open terminals switch at once. The new Leli Light theme is the
  light one to start with. Your current theme becomes the dark one, so nothing changes in dark mode. A host with a
  theme of its own keeps it.
- **Web pages follow along, or keep a mode of their own.** Pages that support light and dark mode follow Leli's
  appearance. To keep a site always light or always dark, choose Page appearance in Edit Web Link. Sites with a
  theme setting of their own keep using it.
- **A web link's servers in its details.** A saved web link's details now show the host it belongs to, with
  Connect or Show, plus any other saved hosts at the same address, so you can attach the page to its server in one
  click.
- **Fix: saved web logins no longer disappear after an update.** The logins were still saved, but Leli sometimes
  didn't see them after an update. It now looks again whenever you come back to Leli and when you open the key's
  menu. Your saved logins should show again without adding them once more.

## 1.9.5

- **Open web links in Leli from other apps.** Leli now tells macOS that it can open web links, so link routers
  and browser pickers list it as a choice. A link sent to Leli opens as a web tab. Leli never makes itself your
  default browser. If a link Leli passes on, such as a download, is sent straight back to it, Leli opens it in
  another browser instead, so it can't go round in circles.

## 1.9.4

- **X11 forwarding that works with XQuartz.** In Edit Host › SSH options, X11 forwarding is now Off, On (ssh -X)
  or Trusted (ssh -Y), for programs that need full access to the X server. With XQuartz installed, Leli tells ssh
  where XQuartz keeps xauth, which macOS's ssh doesn't find on its own, so the server's windows open on your Mac
  without extra options. The editor says when XQuartz isn't installed yet.

## 1.9.3

- **Pages beside a terminal come back too.** When Leli reopens your tabs after a restart or an update, a host's
  terminal comes back with the saved links that were open beside it, at the width you chose. Workspaces keep them
  as well. Only saved links come back, never other pages you visited. This starts with the next restart after
  updating.
- **Right-click to paste, if you like.** In Settings › General › Keyboard and mouse, set "Right-click in a
  terminal" to Pastes, and a right-click pastes the clipboard, like ⌘V. Pasting more than one line asks first.
  Control-click opens the terminal's menu, and Option-right-click still goes to the program, such as tmux.

## 1.9.2

- **Fix: saved web logins are remembered after Leli restarts.** Until now, after a restart or an update the key
  icon in a web page's toolbar no longer offered the logins you had saved, and only Add Login was left. Please add
  your logins once more; from now on they stay. Next to each login Leli now keeps a keychain entry named "Leli web
  login user" with only the user name, so it can list your logins without asking for Touch ID. The password itself
  stays behind Touch ID as before.
- Updating waits a few seconds longer before Leli starts again, so pages you stay signed in to have saved their
  sign-in first.

## 1.9.1

- **Web panels keep their width.** When you drag the divider between a terminal and the web pages beside it, Leli
  remembers the width for that host, and its pages open at that width from then on. Other hosts start at the last
  width you chose. Double-click the divider to go back to the standard width.

## 1.9

- **See everything you're skipping.** When an update jumps over versions, the update window now shows the notes of
  each version in between, newest first, not only the newest one's. This shows from the next update on.

## 1.8

- **Workspaces.** Save the tabs you work with together and open them all again with one shortcut. Choose Shell ›
  Workspaces › Save Tabs as Workspace…, give it a name and tick the tabs: hosts, quick connects, local shells and
  saved web links, with their split, and tmux hosts go back to the same tmux session. Open a workspace from the
  Shell menu (⌃⌘1 to ⌃⌘9 for the first nine), the Dock or the menu bar icon. Tabs that are already open are used
  instead of being opened twice, unless you turn that off. Manage Workspaces… renames, reorders and deletes them,
  and the "Reopen your tabs?" question at launch can save last time's tabs as a workspace. A workspace keeps only
  what's needed to open its tabs again, never what you type or the pages you visit.

## 1.7

- **Type into several servers at once.** Turn on Shell › Broadcast Input (⌥⌘B), or click Broadcast in the status
  bar, and tick the tabs that should get what you type. Whatever you type in a ticked tab, Ctrl-C and arrow keys
  included, goes to every ticked tab, as if typed in each. Tabs you leave unticked keep what you type to themselves.
  An orange bar names the ticked tabs and has a Stop button, and ticked terminals get an orange frame. Pasting
  several lines asks first, and a snippet you start in a ticked tab runs in all of them. A tab that disconnects
  drops out and stays out after it reconnects. Broadcast is off each time Leli starts, and what you type is never
  logged.
- **Fix:** pressing Return in a disconnected tab reconnects it, as the tab says.
- **Fix:** the Sent figure in a tab's details now counts what you type.

## 1.6

- **Back where you left off.** Leli reopens its window at the size and place you left it, on the same screen and in
  full screen if it was. When you quit or update, it remembers your open tabs: hosts, quick connects, local shells
  and saved web links, with their split, and tmux hosts go back to their sessions. At the next start it asks
  whether to reopen them. Choose in Settings › General › Windows and tabs whether it asks, reopens them right away
  or starts fresh. Leli keeps no page addresses or typed text for this, and forgets the list once you've answered.
- **Stay signed in.** Some admin pages sign you out every time the browser quits. Turn on "Keep me signed in after
  Leli quits" in a web link's Login section, and that site's sign-in lasts 30 days, or less if the site says so.
  Leli only lengthens the site's own sign-in cookie; it never stores its contents anywhere else.
- **Copying from programs in tmux works on new servers.** When Leli starts tmux on a server itself, programs
  running in it, such as OpenCode or vim, can now copy to your Mac's clipboard. A tmux you started yourself keeps
  its own settings.
- **Fold the server numbers away.** The Server section in a host's details now has an arrow, like Snippets. Folded,
  Leli stops asking Glances for numbers until you open it again, unless the terminal's status bar shows them.

## 1.5

- **Your servers' vitals, live.** With [Glances](https://github.com/nicolargo/glances) running on a server, the
  server's details show its CPU, memory, load, disk, network, temperature and GPUs every two seconds, with a chart
  of the last ten minutes or hour. Add the server's Glances address, user and password in Edit Host › Server
  metrics and press Test. Leli reads only these numbers, never the list of processes, and only while you look at
  them. The password is kept in your Mac's keychain, on this Mac.
- **The key numbers in the status bar.** A terminal connected to such a server shows its CPU, memory, network,
  temperature and GPU at the bottom; when space is short, CPU and memory.
- **Release notes and updates from the status bar.** The version at the bottom right now shows its build number
  and a note when an update is waiting. Click it for the release notes and an update check.
- **Fix:** web links starting with `http://` that forward to `https://` open again.

## 1.4

- **Web links have their own part of the sidebar.** Your web links are now under "Web links", below your hosts, in
  folders of their own; host folders hold only hosts. A link that belongs to a host is listed there too, with the
  host's name next to it, and still shows with its host. Your links keep their folder names. Drag a link onto
  another folder or use right-click › Move to Folder, and right-click a link folder to rename it.
- **Several pages beside the terminal.** The panel beside a terminal now keeps a tab for each page instead of
  replacing the one it shows. Opening a link that's already there brings its tab forward. Close a tab with its × or
  a middle-click; right-click a tab to move it to a full web tab, open it in your browser or close the other tabs.

## 1.3

- **Saved web logins.** A saved web link can keep the login for its page. The user name and password are stored only
  in your Mac's keychain, on this Mac, and Leli asks for Touch ID or your password each time before it fills them
  in. Add one in the link's Login section; on the page, the new key button in the browser toolbar fills in the login
  form. It only works on that link's own site, and asks first on pages that aren't encrypted. Routers and NAS boxes
  that use the browser's sign-in prompt get "Use Saved Login" and "Save in Leli" there. Deleting a link deletes its
  login.
- **Web pages that belong to a server.** A web link can belong to a host, such as its admin page or a dashboard. It's
  listed in that host's details and right-click menu instead of a folder, opens beside that host's terminal while
  one is open, and searching for it finds the host. Drag a link onto a host to attach it, or onto a folder to detach
  it. Your AI tools can attach links too.
- **Right-click on empty sidebar space** for New Host, New Web Link and Import Hosts.

## 1.2

- **Web pages in the sidebar.** Save the web pages you use next to your servers, such as a router's admin page, a
  dashboard or a wiki, in the same folders as your hosts, with notes. Double-click opens one in a web tab, beside the
  terminal or in your browser; each link chooses. Add them with the + button (hold it) › New Web Link, from a
  folder's menu, or with the new star in the browser toolbar, which saves the page you're on. Saved links stay out of
  Recent, Most used and the statistics. Your AI tools can add and list them too.
- **Fixed: typing in other apps could be blocked after using Leli's browser.** If a page's password field had the
  cursor when you switched or closed its tab, the Mac's secure keyboard input stayed on until Leli quit. That stopped
  text expanders and similar tools from typing. Leli now releases it.

## 1.1

- **Open links in Leli.** Web links you click in Leli, with ⌘-click in a terminal or in your notes, can open right
  inside Leli: in a tab of their own or in a panel beside the terminal. Turn it on in Settings › General › Links and
  choose tab or panel there; each host can choose differently (Edit Host › Links). The browser has back, forward,
  reload and Open in Browser, keeps your cookies and logins between launches, and sends downloads to your default
  browser. Links from other apps still open in your browser as before.

## 1.0.2

- **Tailscale is turned on again when it's off.** If Tailscale had settings of its own, such as an exit node or
  accepted routes, Leli couldn't turn it on ("requires mentioning all"). Leli now only switches Tailscale on and leaves
  every setting as it is.

## 1.0.1

- **Tailscale hosts connect again when Leli was opened from Finder or the Dock.** Leli couldn't read Tailscale's status
  then and said "Tailscale didn't start" even though Tailscale was running. Checking whether Tailscale hosts can be
  reached was affected the same way.

## 1.0

The first public release of Leli, a native Mac terminal for SSH and local shells.

- **Hosts in a sidebar.** Saved hosts and every alias from your `~/.ssh/config`, in folders. Double-click to connect,
  or to jump back to an open tab.
- **Tabs that survive a dropped connection.** Turn on tmux resume for a host and each tab lives on in its own tmux
  session on the server.
- **tmux with the mouse.** Right-click for windows, splits and sessions, each with its shortcut.
- **LAN first, Tailscale when you're away**, for hosts you mark as Tailscale hosts.
- **Snippets, Markdown notes, split view** with up to four sessions, per-server themes and fonts.
- **Keys and known hosts** at a glance.
- **ssh:// links.** Links like `ssh://admin@server:2222` from a browser, chat or another app open in Leli. A saved
  host or `~/.ssh/config` alias opens with its own settings, anything else as a quick connect. Settings › General ›
  "Make Leli the Default" makes Leli the app for these links. Links with a password, or a user or host that would
  read as an ssh option, are refused.
- **Let Claude set it up** through the built-in MCP server. It can't connect to servers or run commands.
- **Updates** come from this repository's releases, checked once a day, and are installed only after the download's
  checksum and signature check out.
