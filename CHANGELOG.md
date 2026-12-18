# Release notes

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
