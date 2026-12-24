# Roadmap

This is a planning list, not a promise of delivery, dates or future licensing terms.
Only what is under "Available now" is in a release. Everything else is not available yet
and may change or be dropped. See [licensing](licensing.md) for
the terms of each release.

Last brought up to date for v0.1.0-alpha.20. The Microsoft Store version 1.0.19 already had part
of what is listed here as new in it.

## Available now (Windows and Linux alpha)

TideDesk is an experimental alpha for Windows x64 and Linux x86-64 (see Linux below).
Every session runs directly between the two computers; TideDesk never relays it. A host
takes one viewer at a time.

**Connecting**

- One program, `tidedesk.exe` (`tidedesk` on Linux), on both computers, with one window
  and a sidebar: This computer, Connect, History, Settings and About. `tidedesk host` and
  `tidedesk view` still run either side alone, and `tidedesk host --headless` suits servers.
- Several sessions at once from one TideDesk, each in its own window, listed with its
  status and a Disconnect for each. (Since v0.1.0-alpha.16.) On Windows, connecting again
  to a computer whose session is open brings that window forward; on Linux the desktop
  decides (see Linux below).
- **Several sessions as tabs:** The viewer window holds one tab per computer, and a tab
  can be opened in its own window and put back; the "+" tab opens Connect. Only what is
  on screen streams: a hidden tab or a minimised window pauses its picture, and its sound
  unless Viewer Settings or the tab's menu keeps it. Showing it again resumes with a fresh
  picture. Files and chat carry on while hidden, and the microphone follows the tab in
  use. Each session runs separately: one that stops answering marks its own tab and
  offers Disconnect, and the others carry on. (Since v0.1.0-alpha.20.)
- **A lost connection comes back by itself:** the desktop viewer keeps the last picture,
  dimmed, and tries for up to five minutes; Stop ends the tries. (Since v0.1.0-alpha.20.)
- Connect by device ID or by address. TideDesk's connection service only introduces the
  two computers and never carries the session; it can be turned off. On the same local
  network a device ID works without the internet. (Experimental.)
- Direct internet connections: the router's port is opened by itself where the router
  allows it, and routers that change ports on one side usually get through. With such a
  router on both sides, the host's router opening its port, a forwarded port or a VPN
  is still needed. (Experimental.)
  See [internet access](internet-access.md).
- **Internet connections over IPv6:** Desktop and Android
  viewers try IPv6 and IPv4 when connecting by device ID. A direct path needs IPv6
  on both computers or IPv4 on both. Sessions are never relayed. (Since v0.1.0-alpha.20.)
- Keep both computers on the same release. From v0.1.0-alpha.16 on, TideDesk says which
  computer to update. v0.1.0-alpha.20 also connects to v0.1.0-alpha.16 up to
  v0.1.0-alpha.18, without what is new since; not every pair of releases has been tried.

**Access and safety**

- An access code that changes after each session unless that is turned off, with
  lock-outs only for the address that guesses wrong.
- Disconnect ends the code that viewer used at once. (Since v0.1.0-alpha.15.)
- A saved password for your own computers, which neither computer ever sends, and
  trusted viewers that connect without a code. (Since v0.1.0-alpha.10.) The password
  works only from a computer that connected before. (Since v0.1.0-alpha.15.)
  Since v0.1.0-alpha.20, the host keeps only something that checks the password
  and cannot be used to sign in. Existing saved passwords must be set again once; viewers
  need the new version to use them with an updated host.
- A typed code or password shows as dots until you tick Show. (Since v0.1.0-alpha.15.)
- Host fingerprint pinning, a red dot on the tray icon while a viewer is connected, and
  a reason shown in the viewer when a session ends.
- Session history of the last 30 days, kept on the computer, where a changed or removed
  entry shows. Problems are listed on the computer; a report about one is sent only when
  you choose to, after reading it in full, and leaves out the other computer's name,
  file names and full internet addresses.
- Settings an administrator can set for every user, for example through Group Policy.
  (Since v0.1.0-alpha.12.)

**Picture, sound and input**

- Video encoded on the graphics card where it has an H.264 encoder (AMD, Intel or
  NVIDIA), falling back to software by itself; decoding with Windows' own decoder.
  (Since v0.1.0-alpha.8.)
- Bitrate that follows the screen's size, and scaling that keeps text readable at any
  window size.
- **Usage profiles:** Office, Gaming, Slow connection and
  Battery saver set picture quality and frame rate together, within the host's
  bandwidth ceiling. Desktop and Android viewers remember the choice. See
  [usage profiles and Game Boost](game-boost.md). (Since v0.1.0-alpha.20.)
- **Picture size:** The desktop viewer can ask the host for a
  smaller picture: no larger than the session's window, or half size. The host's own
  screen is left as it is. A smaller picture uses less of the connection; small text
  can be harder to read. The full size stays the default, and both computers need this
  release. See [interaction controls](interaction-controls.md). (Since v0.1.0-alpha.20.)
- **Monitor switching:** Desktop and Android viewers can switch a
  Windows or Linux X11 host's monitor during a session when the host permits it. Wayland
  hosts cannot switch: the desktop grants one screen stream. See
  [interaction controls](interaction-controls.md). (Since v0.1.0-alpha.20.)
- The host's sound on the viewer.
- Talk to the host: the viewer's microphone on the host's speakers, off on both sides,
  and nothing is captured until the host agrees. The viewer does not hear its own voice
  come back (with Windows 10 version 2004 or later on the host). (Since v0.1.0-alpha.15.)
- Keyboard and mouse control, two-way text clipboard sharing, safe mouse handoff,
  separate cursor indicators and changeable shortcuts. See
  [interaction controls](interaction-controls.md).
- A keyboard switch like the mouse one, and one shortcut that turns all input off to
  only watch. The host can allow or refuse the viewer's keyboard on its own.
  (Since v0.1.0-alpha.15.)
- The host's own TideDesk windows ignore the viewer's clicks and keys (since
  v0.1.0-alpha.15), and the viewer is told when that happens (since v0.1.0-alpha.16).
- Game Boost, opt-in: a 60 FPS target with lower buffering, switched live. (Experimental;
  see [Game Boost](game-boost.md).)

**Files and chat** (since v0.1.0-alpha.12)

- Copy files to the host by dropping them on the viewer's window, and send files back
  from the host. Files go directly between the two computers, never through a server.
- Send whole folders, and cancel a file on its way without ending the session. A list
  of files on their way, with size, progress and speed, on both computers.
  (Since v0.1.0-alpha.15.)
- **Files checked as they arrive:** Every file sent, every file of a
  folder and every pasted file is checked to have arrived whole, exactly as the other
  computer sent it, before it gets its name. A file that does not match is not saved and
  is sent once more by itself; if that fails too, its row says so. Received files keep
  the time they were last changed. When a file is a program, the question about it says
  so, and for a folder or a paste how many are. A file sent from a Linux computer where
  its owner could run it (a script, say) can be run on a Linux computer it arrives at,
  when the person there answered a question that said it is a program. A program sent
  from Windows is never made runnable on Linux. Both computers need this release; with an
  older one, files arrive as before. Not tried on two computers yet. (Since v0.1.0-alpha.20.)
- **Files that go on after a lost connection**, a transfer bar with Pause and Resume, and
  small files sent together. Unfinished files are kept for as long as Settings says. Large
  transfers wait while the picture or the input has something to send.
  (Since v0.1.0-alpha.20.)
- **Copied files, pasted on the other computer:** Off
  until turned on in the host's Settings and in Viewer Settings, and each computer is
  asked once. Copy files or folders in the file manager on one computer, then use **Paste files
  here** (on Linux it names the folder) on the other: Ctrl+Alt+P or a tab's menu on the viewer, the tray menu on the
  host. TideDesk saves them in Downloads/TideDesk, marked as downloaded, and never
  replaces a file. The names go to the other computer as soon as they are copied, and
  the files can be taken while they are offered; a viewer that controls the host can
  take any file the host's user can open. Both computers need this release. On Linux it works where
  the desktop lets TideDesk see copies, which GNOME on Wayland does not. Not on Android. (Since v0.1.0-alpha.20.)
- Chat between the viewer and the host.

**Agent control** (experimental, since v0.1.0-alpha.20)

- A compatible AI agent can work on this computer or, through the viewer, on a host, within
  what the host allows. Its control window ends it. Tested on Linux with X11; input on an
  unlocked Windows desktop still needs testing. See [agent control](agent-control.md).

**Licence**

- Free for personal, non-commercial use. TideDesk Solo licenses work use and is activated
  under Settings, Licence (since v0.1.0-alpha.14). See
  [tidedesk.app/pricing](https://tidedesk.app/pricing/).
- **Company computers** (since v0.1.0-alpha.20): on a computer managed by an organisation
  (joined to an Active Directory domain or to Microsoft Entra ID, or enrolled in device
  management such as Intune), TideDesk works without a licence for a 14-day trial, then for
  8 hours of sessions a month, counted once for the computer (Freeware License 1.1, section 3).
  Personal computers, including ones that only added a work account, are not affected.
  TideDesk reads this from Windows on the computer itself and sends nothing anywhere. For
  work without limits: TideDesk Solo, [tidedesk.app/pricing](https://tidedesk.app/pricing/).
- Your licences on [tidedesk.app/licence](https://tidedesk.app/licence/), opened with a
  link sent by email. You can add a password, two-factor sign-in with an authenticator app
  and ten recovery codes, and have the browser remembered for 30 days.

**Linux** (x86-64, since v0.1.0-alpha.18)

- The viewer, and the host on an X11 (Xorg) desktop or on a Wayland one through the
  desktop's own screen sharing, which asks the person at the computer first. Screen, sound
  (PulseAudio or PipeWire), keyboard and mouse. A .deb for Debian 12 and Ubuntu 22.04 or
  later, and a tar.gz with an installer for one user, on the releases page; both were
  installed, started and removed on Debian 12, Ubuntu 22.04 and 24.04 before publishing.
- On a Wayland desktop TideDesk's own window is locked while the viewer has control. Since
  v0.1.0-alpha.20, moving the mouse at the host takes the pointer back there too, where
  the desktop reports the pointer's position, and connecting again to an open session asks
  the desktop to bring its window forward, using the Connect click; the desktop decides
  whether to grant focus. On X11 the window manager decides.
- Still to confirm: a two-computer check with a Linux desktop on this release.

**Android viewer** (experimental, since v0.1.0-alpha.12)

- Connect by device ID or address with the access code; touch or touchpad control, zoom,
  saved computers and settings. Not yet: passwords, trusted viewers, files and chat.
- The latest Android download came with v0.1.0-alpha.15 and connects to computers on
  that release only. Later releases have no Android download yet, so the host's sound on
  Android (built since v0.1.0-alpha.17) and the Android parts of the entries above are not
  in a download yet.

**Installing and updating**

- On Windows, a ZIP or a setup program that installs for one person without an
  administrator (since v0.1.0-alpha.20), or the Microsoft Store.
- The Microsoft Store version offers its updates in the window and the tray, and installs one
  only when you say so, never during a session. (Since v0.1.0-alpha.20.)

**Still to confirm**

- Two-computer, multi-monitor and mixed-DPI checks of recent changes, and two-computer
  gameplay and end-to-end latency for Game Boost.
- The executables are not code-signed yet; see the [code signing policy](code-signing-policy.md).

## Planned

Where an item has an issue, follow it (Subscribe, on its page) to hear when it ships.

- **The Android viewer on Google Play**, beside the download on the releases page.

## Ideas, not scheduled

Say on the issue whether it would help you.

- **A sharper picture when the viewer's window is larger** than the picture the host
  sends. ([#6](https://github.com/cristiangirlea/tidedesk/issues/6))

## Known issues

- Ctrl+Alt+C sent by some automation tools lowers the host's volume, and other letters
  with Ctrl or Alt act as media keys. Typing on the keyboard is not affected.
  ([#7](https://github.com/cristiangirlea/tidedesk/issues/7))

The release notes of each [release](https://github.com/cristiangirlea/tidedesk/releases)
list its known issues in full.

## Game mode: keyboard, mouse and streaming

The first gaming goal is fast, responsive picture and sound with keyboard and mouse.
Video on the graphics card and Game Boost are the start. Planned, not scheduled:

- Bitrate and frame rate that adapt to the connection, rather than a fixed promise.
- Relative mouse input for game cameras, with an easy way to release the mouse.
- Measurements that tell the network apart from the computers' own work, and checks on
  two computers before calling the mode ready for games.

Controllers and USB devices are outside this goal and will not delay it.

## Exploration, not scheduled

- Sharing USB devices over the session, starting with a tested list of devices, with
  approval for each device and a visible stop. Storage devices and security keys would
  never be shared by themselves.
- Game controllers, as an optional, separately installed part. Windows drivers have their
  own [signing requirements](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/driver-signing),
  and [MSIX packages do not install drivers](https://learn.microsoft.com/en-us/windows/msix/packaging-tool/tool-known-issues).
- Optional two-factor sign-in on the host, with no TideDesk account.
- Seeing and answering Windows permission prompts from the viewer, subject to a security
  review.
- Image clipboard and the host's own cursor shapes.
- macOS, and an iOS viewer.
