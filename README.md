# Leli

**Your command deck for SSH and local shells.**

Leli is a native Mac terminal with local shells and SSH tabs. Your servers in a sidebar, tabs that survive a dropped
connection, tmux you can drive with the mouse, and notes, keys and statistics right next to the terminal.

Website: [leli.sh](https://leli.sh)

## Download

Get the latest **Leli-x.y.z.dmg** from [Releases](https://gl.tst.wtf/thomas/leli-releases/-/releases/permalink/latest), open it and
drag Leli to Applications. Leli is signed with a Developer ID and notarized by Apple.

Requires macOS 14 Sonoma or later, on Apple silicon or Intel.

Leli checks for updates once a day (Settings › Software Update) and installs them after checking that the download is
intact and signed by the same developer.

## Highlights

- **Double-click and you're in, from anywhere.** Saved hosts and every alias from your `~/.ssh/config` in a
  sidebar. At home Leli connects over your LAN; on the road it can switch to Tailscale by itself.
- **Your work survives the Wi-Fi.** Every tab can live in its own tmux session on the server: close the laptop,
  lose the connection, quit the app, and the next connect puts you back where you were.
- **tmux without the cheat sheet.** Right-click for windows, splits and sessions, each with its shortcut.
- **Screens too.** Save VNC and RDP machines next to your servers; they open in Screen Sharing or Windows App,
  through an SSH tunnel if you like. VNC screens can also open in a tab, with copy and paste both ways.
- **SSH tunnels you can see.** Draw a tunnel from your Mac through a server to a service. Leli lists what's running on the
  server, Docker containers included, and suggests a free port. A web link can start its tunnel before the page opens.
- **Files beside the terminal.** Your Mac's files and the server's, or two servers, side by side: drag files across, edit
  them in your Mac apps and change permissions. It runs over the ssh login you already have, with nothing to install on the
  server.
- **See which AI agent needs you.** Claude Code and other programs that report their status get a mark on their tab:
  working, waiting for you, done or failed.
- **Snippets.** Search and run your saved commands and scripts with ⇧⌘P. Leli checks that a snippet fits the server's
  system, and keeps track of which setup scripts already ran on which server. If you like, an AI of your choice writes
  the script and you read it first.
- **Notes for every server** in Markdown, with checklists and copyable code blocks, all searchable.
- **Split view** with up to four sessions, per-server themes and fonts, eleven built-in themes.
- **Keys and known hosts** at a glance: create keys, copy them to a server, remove an outdated host key.
- **Quick connect and ssh:// links.** Type `user@host:port`, or click an `ssh://` link anywhere; Leli can be your
  default app for them.
- **Links open in Leli, if you like.** Web links you click in a terminal or in your notes can open in a tab or in a
  panel beside the terminal, chosen per host. Off by default; downloads go to your browser.
- **Web pages next to your servers.** Save admin pages, dashboards and wikis in the sidebar's own Web links part,
  in folders, with notes, and keep several open beside the terminal. Save a page's login with it, and Leli fills it
  in after Touch ID. Away from home, a page can open through Tailscale, at the same address or one of its own.
- **Your servers' vitals.** With Glances on a server, its details show CPU, memory, load, disk, network,
  temperature and GPUs live, with a chart of the last hour, and the terminal's status bar shows the key numbers.
- **Back where you left off.** The window reopens as you left it, and Leli offers to reopen your last tabs, split
  and tmux sessions included.
- **Statistics for the curious.** Sessions, time and data per host, and a Nerd Stats page with the half-life of your
  connections and a guess at the host you'll open next. Worked out on your Mac, and it stays there.
- **Workspaces.** Save a set of tabs, split and tmux sessions included, and open them all again with ⌃⌘1.
- **Type into several servers at once.** Tick the tabs, and what you type in one goes to all of them; pasting
  several lines asks first.
- **Let your AI set it up.** A built-in MCP server lets Claude, Codex, OpenCode, Copilot and other MCP clients add
  hosts, notes, snippets and web links for you. It can't connect to servers or run commands.
  [How to connect it](docs/mcp.md).

## Privacy and security

- **No SSH passwords stored.** Leli runs the system's own `/usr/bin/ssh`; passwords and passphrases go straight to it.
- **Screen passwords aren't stored either.** A VNC screen in a tab asks for its password at every connection, hands it
  to the server and forgets it. VNC itself isn't encrypted, so use an SSH tunnel outside a network you trust. Copied
  text is shared with the server only while its screen has the keyboard, and never what a password manager marks as
  secret.
- **Web logins stay in your keychain.** A login you save with a web link is kept only in your Mac's keychain, on
  this Mac, and Leli asks for Touch ID or your password each time before filling it in, only on that link's site.
  A server's Glances password is kept in the keychain on this Mac too; Leli reads it without asking, every time it
  fetches the numbers. If you use Write with AI, its API key is kept there the same way.
- **Files go straight between your Mac and your server** over ssh; between two servers, they pass through your Mac without
  being saved there. Leli stores no file names or folders, apart from the start folder you choose for your Mac's side. While you
  edit a server's file, a copy is in a private temporary folder on your Mac; Leli removes it when you're done. The transfer log
  is gone when you close it, unless you save it. Leli deletes something on a server only after you confirm it.
- **Only public keys are read.** Private keys are left to ssh, and no key is ever changed or deleted.
- **Your data stays on your Mac** in `~/Library/Application Support/Leli`. No accounts, no analytics, no tracking.
  The statistics are local and never contain what you type or what a server prints.
- **The only network requests Leli makes itself** are the update check against Leli's releases on gl.tst.wtf (once a
  day, and when you ask), the server numbers from the Glances addresses you enter, and reachability checks of your
  hosts' ssh, VNC and RDP ports: for a host whose details you open, and for all of them at launch if you switch that
  on. Find Services in SSH Tunnels asks your server over ssh what's running there, only when you click it, and saves
  nothing. When you open a web link that may use Tailscale, Leli also checks whether its server answers. If you set up Write
  with AI, Leli contacts the service you chose, and only when you press Write, Change, Load List or Test. It sends what
  you typed there, the systems the snippet is for and the script you want changed, never host names, notes or anything
  from a terminal. What the service keeps is up to the service. Leli's browser loads only the pages you open, and Leli
  keeps no record of them. To reopen your last tabs it remembers which saved links were open, never other page
  addresses.

## Feedback

Found a bug or have an idea? Open an [issue](https://github.com/zaybon/leli.sh/issues).

## Acknowledgements

Leli stands on the work of other people. Thank you to:

- [SwiftTerm](https://github.com/migueldeicaza/SwiftTerm) by Miguel de Icaza and contributors, the terminal inside
  Leli, and the projects it builds on: [xterm.js](https://github.com/xtermjs/xterm.js),
  [libsixel](https://github.com/saitoha/libsixel) and
  [Powerline Extra Symbols](https://github.com/ryanoasis/powerline-extra-symbols)
- [RoyalVNCKit](https://github.com/royalapplications/royalvnc) by Royal Apps, which draws VNC screens, with
  [CryptoSwift](https://github.com/krzyzanowskim/CryptoSwift) and D3DES by Richard Outerbridge. This product includes
  software developed by the "Marcin Krzyzanowski" (http://krzyzanowskim.com/).
- the makers of the color themes: [Solarized](https://github.com/altercation/solarized),
  [Nord](https://github.com/nordtheme/nord), [Gruvbox](https://github.com/morhetz/gruvbox),
  [Bluloco](https://github.com/uloco/bluloco-dark-syntax), [Breeze](https://kde.org) and the
  [iTerm2 Color Schemes](https://github.com/mbadolato/iTerm2-Color-Schemes)
- the tools Leli works with: [OpenSSH](https://www.openssh.com), [tmux](https://github.com/tmux/tmux),
  [Tailscale](https://github.com/tailscale/tailscale), [Glances](https://github.com/nicolargo/glances),
  [XQuartz](https://www.xquartz.org), [zlib](https://zlib.net) and the [Model Context Protocol](https://modelcontextprotocol.io)

Names, licenses and links are in [Acknowledgements.txt](Acknowledgements.txt) and in the app: Settings › About ›
Acknowledgements.

© 2026 Thomas Hodek
