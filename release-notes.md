TideDesk @VERSION@: remote desktop for Windows x64 and Linux x86-64, free for personal, non-commercial use.

License: TideDesk Freeware License 1.1 (see LICENSE in the ZIP). Business use requires separate written permission, except on a computer managed by an organization, where the license allows it for 14 days, then 8 hours of sessions a month: a TideDesk Solo subscription from https://tidedesk.app/pricing/ is that permission (the TideDesk Commercial License 1.0 at https://tidedesk.app/terms/), or an Enterprise agreement. Releases supplied under earlier licenses stay under them, and previously published AGPL releases retain their original permissions.

Download @ZIP@ and extract it, or run tidedesk-@VERSION@-windows-x64-setup.exe, which installs TideDesk for you only, with no administrator prompt. Run TideDesk on both computers.

Linux: tidedesk_@VERSION@_amd64.deb for Debian 12 and Ubuntu 22.04 or later (`sudo apt install ./tidedesk_@VERSION@_amd64.deb`), or tidedesk-@VERSION@-linux-x86_64.tar.gz for any 64-bit PC with glibc 2.35 or newer: extract it and run `./install.sh` to install for one user, no administrator needed (`./install.sh --remove` takes it away again). Its README.txt says what the Linux build needs and does. The Linux files and their SHA-256 are added by the release run after the Windows ones, so they can arrive a few minutes later.

@SIGNING@

**Experimental alpha, not a stable release.** Sessions have been run between two computers, Windows to Windows and with a Linux host, on one network and across the internet. Game Boost is opt-in and off by default and experimental; gameplay over two computers and the end-to-end delay have not been measured yet.

## New in this release

Everything new since v0.1.0-alpha.18, the last release with downloads for Windows and Linux. The Microsoft Store version 1.0.19 already had part of it.

### After updating

- **Set your saved password again.** The host no longer keeps anything that could be used to sign in with the saved password, so the one set before cannot be carried over. TideDesk removes it at the first start and says "Set your saved password again to use it with this version." Trusted viewers and the access code are not affected. (#519)
- **Update the host too if you connect with an access code.** To a host on v0.1.0-alpha.18 or older that this viewer has not checked before (by an earlier connection, its device ID or its fingerprint), a viewer on this release does not prove the code the older way: it asks for TideDesk to be updated there. See **Protocol v12**. (#218)
- **An access code alone no longer shares the clipboard, and files are asked about each time.** See **Protected settings**. (#210)

### Protocol v12, and still connects to alpha.16, alpha.17 and alpha.18

- **This release speaks protocol v12 and still connects back to v6.** Its range is v6 to v12, so it reaches v0.1.0-alpha.18 at v7, and v0.1.0-alpha.16 and v0.1.0-alpha.17 at v6, without the features added since. Monitor switching, pausing a hidden session, profiles, a smaller picture, coming back after a lost connection, checked files and pasted files need this release on both computers. A viewer on v0.1.0-alpha.18 has connected to a host with most of these changes; other pairs of releases have not been tried, so update both together, as before. Releases from v0.1.0-alpha.15 back use an older protocol and are still told which computer to update. (#548, #218, #597)

### Licence

- **Company computers.** On a computer managed by an organisation (joined to an Active Directory domain or to Microsoft Entra ID, or enrolled in device management such as Intune), TideDesk now works without a licence for a 14-day trial, then for 8 hours of sessions a month, counted once for the computer; after that, new sessions wait for the next month or a licence. The Share tab shows the days left, or the hours used and left this month; from 2 hours a small mark shows in the viewer's window (never on the shared screen), and a session is warned 10 minutes before it ends. Setting the clock back changes nothing. A TideDesk Solo licence on that computer lifts the limits. A home lab on its own domain can press **This computer is mine**. Personal computers, including ones that only added a work account, are not affected. TideDesk reads this from Windows on the computer itself and sends nothing anywhere. This has not been tried on a real managed computer yet. (#92, #547)
- **The licence comes with the program.** The TideDesk Freeware License 1.1 is in the ZIP, the Store package and the Linux downloads as `LICENSE`, and TideDesk shows it. The terms of use have a new date: a TideDesk used before keeps working and shows a notice about them once, with **OK**. (#505)
- **A licence stays on its computer.** A new device key and the licence's clock are kept on this computer only, sealed for the computer and the account, so a licence bound to one computer no longer follows a Windows profile that roams to others. A key made before keeps working. (#507)
- **The licence field says what to paste**: the signed licence text, from its BEGIN line to its END line. (#495)

### Protected settings

- **What each way in allows.** The host now keeps, as a protected setting for each Windows user, what a viewer may do by the way it got in. With the access code: the screen, sound, mouse and keyboard, no clipboard, and files asked about each time. With the saved password, or as a trusted viewer: everything. Changing this shows Windows' administrator prompt, and needs TideDesk in a folder only administrators can change, such as Program Files; other copies, the setup program's included, keep these defaults. A change applies from the next session. (#210)
- **View only.** One choice turns the mouse, keyboard, clipboard and files off for a session. (#210)
- **Protected changes are written to the history**, each with what it changed. (#210)
- **With the administrator prompt turned off**, protected changes are refused while a session is on: "End the session to change this". (#210)
- **Trust and Remove say what happened, beside the viewer it is about.** A change confirmed against an old list is refused, so a window left open can no longer bring back a viewer another window removed. A removal applies at once even when it could not be saved. Not tried yet with a real administrator prompt. (#861)
- **A settings folder that had to be repaired lets nobody in.** Every account on the computer whose settings were in it starts with no trusted viewers and no saved password, instead of going back to the settings of an earlier version. (#870)

### Sessions

- **Several sessions at once, as tabs.** The viewer's window has a tab for each computer, and "+" for the connect page. A tab's menu takes its session out into a window of its own and puts it back. Only a session you can see gets pictures: a hidden tab or a minimised window pauses its video and comes back with a fresh picture. Sound from sessions not on screen is off unless you turn on **Play sound from sessions not on screen** in Viewer Settings, or choose it for one tab. The microphone and the clipboard belong to the session in front; files and chat keep working while a session is hidden. **Not responding** shows for each tab, with **Disconnect**. Ctrl+F6 gives the tab bar the keyboard. Closing TideDesk's window hides it while sessions go on. Pausing needs this release on the host too; an older host's hidden session is only made silent. Taking a session out and putting it back, and telling a minimised window on each desktop, were checked by tests, not yet on screen with two computers. (#354)
- **Switch the host's monitor during a session.** The viewer's **Monitor** menu, or Ctrl+Alt+D, shows another of the host's monitors without ending the session; the Android viewer has the choice in its session menu. The host's setting **Viewers may switch monitors** allows trusted viewers (as it comes), every viewer, or nobody. When the monitor being shown goes away, a viewer that is allowed moves to the main one. Windows hosts, and Linux hosts on X11; a Linux host on Wayland answers that it cannot. Needs this release on both computers. Tried on two virtual monitors, not yet on two real ones. (#548)
- **A host whose screens are all off says so.** The viewer and the host's window show "This computer's screens are all off. Turn one on, or add a virtual display." Before, the session ended with a capture error. Windows hosts. (part of #268)
- **A lost connection comes back by itself.** When a session drops, the desktop viewer keeps the last picture, dimmed, under "Connection lost. Reconnecting…" with the time left, and tries for up to five minutes; **Stop** ends the tries. Nothing you type or click reaches the host meanwhile. The host keeps the place for that viewer only. Disconnecting on either side never reconnects. Needs this release on both computers. (part of #710)
- **The host keeps its screen on during a session**, and says so when it goes off or is locked anyway: the viewer, on Android too, shows one line until it is back. (#681, #683)
- **The host's log says why no picture goes out** when that lasts, and which viewer holds a busy host. (#817, #768, #853)
- **Linux host on GNOME: a monitor change ends the sharing cleanly.** When a monitor's size or scale changes, one is plugged in or out, or the lid closes, the viewer is told "the screen changed; reconnect to restart sharing", and the next session has the new size. Not tried on a real GNOME desktop yet. (#405)

### Files

- **The receiving side is asked before a file is saved.** A file or folder that arrives waits for **Save**, **Save all this session**, **Refuse** or **Refuse all**; nothing of it is written before. The question counts down from 60 seconds, then the file is refused as nobody answered. Trusted viewers are asked too, and a new connection asks again. For a viewer that came in with the access code, the host is asked about every file, whatever the settings say. Two new settings, both off: **Save files from the viewer without asking** on the host, which is a protected setting, and **Save files from the host without asking** in Viewer Settings. An older release on the other side shows the new reasons in English. (#214)
- **A transfer bar, with Pause and Resume.** Both windows show what is moving, how much is left and how fast. Either side can pause all of a session's files and resume them. (part of #710)
- **Files continue after a lost connection.** When the session comes back by itself, files, folders and pastes on their way go on where they stopped. A single file of 4 MiB or more is also kept for later when the session does not come back: sending the same file again sends only the rest. **Keep unfinished files for** in Settings says how long (24 hours as it comes, up to 30 days), shows how much they take and has **Remove now**. Ending the session yourself removes them on both computers. (part of #710)
- **Every file is checked before it gets its name.** A file that arrived damaged is not saved and is sent once more by itself; if that fails too, its row says so. Received files keep the time they were last changed. A question about a file says when it is a program. (part of #710)
- **Large transfers make way for the screen.** Files wait while the picture, the mouse or the keyboard has something to send, so a large file should no longer make the session lag. (part of #710)
- **Folders and pastes of many small files go faster**: small files travel together. (part of #710)
- **Copy files here, paste them there.** Copy files or folders in the file manager on one computer, then use **Paste files here** on the other: Ctrl+Alt+P or a tab's menu on the viewer, the tray menu on the host (on Linux it names the folder they go to). They are saved in Downloads/TideDesk and never replace a file. Off until you turn it on in the host's Settings and in Viewer Settings, and each computer is asked once. The names go to the other computer as soon as you copy, and the files can be taken while they are offered; a viewer that controls the host can take any file the host's user can open. On Linux where the desktop lets TideDesk see copies, which GNOME on Wayland does not. Not on Android. (part of #356)
- **The size limit is shown before you send.** The host sees the viewer's largest file and what goes over it, and a folder that arrived in part says **Partially saved** on both computers.
- **A folder renamed or moved while it arrives** still gets the rest of its files. (#741)
- **A host without a window refuses at once** what it would have to ask about, with a reason, unless saving without asking is turned on there. (#767)

### Clipboard

- **Linux: password managers' copies stay on your computer on Wayland too.** On a Wayland desktop that offers it (KDE, wlroots), TideDesk reads a copy's "secret" mark there, and through X11 otherwise. A mark that cannot be read in time counts as private. Not tried with a real password manager on a real desktop yet. (#542)
- **Only the session in front shares the clipboard**, with several sessions open. (#354)
- **Two TideDesk programs no longer lose each other's answers** about sharing the clipboard or copied files. (#869)

### Access

- **The access code can no longer be guessed from what a viewer sends.** A computer that only pretends to be your host learns nothing it could try codes against. This needs this release on both computers: to an older host, a viewer proves the code the earlier way only when it has connected to that host before, reached it by its device ID or was given its fingerprint. (#218)
- **A host this viewer has not checked must know the code.** The viewer refuses such a host unless it proves it knows the access code; with no code typed, it says "This host has not been checked yet: type the access code to connect". A trusted viewer that sends a wrong code is no longer let in. (#569)
- **The saved password cannot be read from the host.** The host keeps only what it needs to check the password, which cannot be used to connect. See **After updating**. (#519)
- **The dashes appear by themselves** in a device ID and an access code while you type, on Android too. (#772)

### Connections

- **Internet connections over IPv6**, next to IPv4, directly between the two computers as before. A typed IPv6 address connects over IPv6. By device ID, viewers try both when the connection service gives an IPv6 address; until it does, IPv4 works as before. Wrong codes from strangers on IPv6 are counted for their whole network. Not tried between two real IPv6 networks yet. (#127)
- **What the router is asked for.** Settings, Network says under **Ask the router to open TideDesk's port** that TideDesk asks for one port, for a limited time, closed again when TideDesk quits. (#225)
- **A host whose internet address changes is found again sooner**: it tells the connection service at once instead of after about nine seconds. (#517)

### Security

- **The QUIC library updated.** TideDesk now uses quinn-proto 0.11.19 and quinn-udp 0.5.16, which fix RUSTSEC-2026-0523, RUSTSEC-2026-0524 (a prepared packet could stop a viewer or make it ask for a great deal of memory) and RUSTSEC-2026-0538. (#656)
- **Linux: the D-Bus library updated.** TideDesk now uses zbus 5.19.3 and zvariant 5.15.2, which fix RUSTSEC-2026-0724, RUSTSEC-2026-0740, RUSTSEC-2026-0741 (another program on the same computer could cut TideDesk off from the desktop or make it use a great deal of memory) and RUSTSEC-2026-0752. (#895)
- **The Linux tray ends sharing as the window does.** **Disconnect**, **Quit** and **Accept new connections** there now also end the access code a viewer used, so it cannot come straight back. (#735)

### Picture and sound

- **Profile**, in Viewer Settings and on Android: **Office** (as it comes: the host's bitrate, up to 30 pictures a second), **Gaming** (less delay, up to 60 where the host allows), **Slow connection** (half the host's bitrate) and **Battery saver** (the graphics card only; the viewer is told once where there is none). A viewer never raises what the host has set. The host's quality settings have a reset button. With an older release on the host, a profile turns Game Boost on or off only. (#46)
- **Picture size**, in Viewer Settings: the host's own size (as it comes), the size of the viewer's window, or half. The host makes the picture smaller before sending it, never under 360 pixels. A Linux host on Wayland with display scaling sends its full size. Needs this release on both computers. How much traffic it saves has not been measured. (part of #48)
- **Sharper enlargement** is in Viewer Settings and has no effect yet; the page says so. (part of #48)
- **A rotated monitor is shown the right way up**, and the pointer lands where the viewer sees it. Windows hosts. (#550)
- **The pointer follows a resolution or rotation change** made during a session. Windows hosts and Linux hosts on X11. (#558)
- **Linux host: no sound lost under load.** (#393)
- **Linux: sound with newer sound servers** that refused TideDesk on a new account or in a container. (#738)
- **A resolution or bitrate change the graphics card refuses** no longer ends or slows the picture: the host goes on as it was and tries again. (#851)
- **Linux host on Wayland:** where the desktop reports the pointer's position, moving the mouse at the host takes the pointer back and the viewer shows its amber arrow, as on Windows; and with monitors at different scales the viewer's wheel is no longer refused now and then. The desktop's agreement is remembered only when it allowed control, so one given for watching only is asked again. Clicks are no longer refused while the desktop reports no place for the pointer. (#592, #610, #737, #880, #885)

### Linux viewer

- **On Wayland, the host's pointer follows the viewer's mouse** without a click first. (#634)
- **On Wayland, the viewer types in the keyboard layout in use**, such as the second of two, with no stray character before the first text. (#273, #605)
- **Connecting again to a computer with an open session brings that session forward** on Wayland too. (#378)

### Android viewer

The Android viewer is not among the downloads here.

- **The Keyboard button works at the first tap** on Android 11 and 12; a second tap closes the keyboard. (#555)
- **Also on Android:** the host's monitors in the session menu, **Profile** with Gaming (it replaces "Smoother video"), IPv6, and the new way of proving the access code.
- **The connect screen says why a session ended.** (#694, #713)

### Reliability

- **A Windows host with an AMD graphics card no longer holds on to a few system handles after each session.** (#606)
- **The third-party notices in every download name every library the build uses.** (#622)

### Agent control (experimental)

- **A compatible AI agent can work on a desktop** through TideDesk: this computer with `tidedesk mcp --local`, or a host through the viewer with `tidedesk mcp --remote`, within what the host allows. It sees one display, and can click, drag, send shortcuts and write text in supported fields. Its control window ends it at any time. Local control acts as you on your own desktop, so start it only for an agent you would let use your computer. Tested on Linux with X11; on an unlocked Windows desktop, clicks, keys and text fields have not been tested yet. [Agent control](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/agent-control.md) (#719)

### Installing and updating

- **A setup program** beside the ZIP: it installs for you only, adds a Start menu entry and an uninstaller, and updates the copy it installed. Uninstalling keeps your settings. Unsigned, as the ZIP is. (#368)
- **The Microsoft Store version offers its updates** in the window and the tray, and installs one only when you press **Update now**, never during a session. **Leave it to the Store** turns this off. Not tried yet with a real Store update. (#45)

## Introduced in v0.1.0-alpha.18

### Protocol v7, and still connects to alpha.16 and alpha.17

- **v0.1.0-alpha.18 moved to protocol v7 and still connects to v6.** Host and viewer now speak a range of protocol versions and agree on the older of the two sides' newest. This release's range is v6 to v7, so it reaches v0.1.0-alpha.16 and v0.1.0-alpha.17 at v6; there, a folder goes one file at a time, as before (see **Files**). Two computers on different releases have not been tried together yet, so update both together, as before. Releases from v0.1.0-alpha.15 back use an older protocol and are still told which computer to update. (#459, #362)

### Licence

- **Freeware License 1.1.** This release comes with the TideDesk Freeware License 1.1. On a computer managed by an organization it allows business use for 14 days, then 8 hours of sessions a month. Releases supplied under earlier licenses stay under them. The terms of use have a new date: a TideDesk used before keeps working and shows a notice about them once, with **OK**. (#92)
- **The activation code.** **Settings**, **Licence** has a field for the licence's activation code, below the licence ID; you can also paste both into the licence field, licence first. When the code is missing or wrong, TideDesk says so and where to find it: your licences page at https://tidedesk.app/licence/.
- **Switch to yearly on your licences page.** A monthly licence's page in **Settings**, **Licence** now links to https://tidedesk.app/licence/, where the switch is made.
- **A clock set back is noticed.** A saved licence is not used while the computer's clock reads earlier than the day the licence was issued, or more than a day before the latest day TideDesk saw with it. A licence made for another computer is not used here either. **Settings**, **Licence** says why, and TideDesk checks with the licence service again within a day. (#221)

### Protected settings

- **Windows' administrator prompt guards the settings that let someone in.** Trusting a viewer, setting the saved password, unticking **New code after each session** and sharing when started at sign-in now show Windows' administrator prompt. **Yes** keeps the change; **No** keeps nothing. On a standard account, the prompt asks for an administrator's password. These settings are kept where only an administrator can change them, so a viewer using the host's mouse and keyboard cannot approve these changes: its clicks cannot reach the prompt. (part of #210)
- **Taking access away applies at once.** Removing a viewer or the password, turning new codes back on and turning start-up off take effect straight away; the prompt only makes them last. (part of #210)
- **Only when TideDesk is installed.** Windows is asked only when tidedesk.exe is in a folder users cannot change, such as Program Files. A copy run from another folder, such as Downloads, saves changes as before, and its window says to install it to protect them. (part of #210)
- **Refused during a session where Windows would not stop the viewer.** While a viewer is connected, changes that let more in are refused when the administrator prompt is turned off, when Windows elevates without asking, or when TideDesk runs as an administrator. The window says why. (part of #210)
- **Your settings move over when you choose.** Trusted viewers, the password and these settings from an earlier release keep working until the first confirmed change, or **Protect them**, moves them. Once they are protected, a host started at sign-in shares only if that was confirmed at the prompt. `--trust-viewer`, `--untrust-viewer`, `--set-password` and `--remove-password` ask in the same way. (part of #210)

### Connections

- **Hosts check the connection service's replies.** With the updated connection service, a host checks that each reply really comes from it, so a forged reply can no longer point it at another computer or take it off the service. With the connection service as it was, the host falls back to the earlier way after about three seconds, without that check. (#220)
- **Fewer introductions per viewer.** One viewer network can ask a host for at most 10 connections a minute through the connection service. The host guesses a viewer's next ports only when the connection service has checked that viewer's address. (#220)
- **One address cannot hold every place to sign in.** An address, or one IPv6 network, can hold only 2 of the 32 connections still setting up encryption, so strangers no longer keep everyone else out until they time out. Computers that came in before are not limited. (#327)
- **Less memory held for strangers.** Until a viewer is let in, the host drops the picture and sound packets it receives from it, instead of keeping up to 256 KB of them for each connection. (#326)

### Sessions

- **The same plain words in TideDesk's window.** When a session ends, TideDesk's window now gives the same plain reason as the session's own window, not the technical one. The technical reason stays in the log. (#421)
- **One session per computer, however it is typed.** Typing a computer's address another way, with or without the default port or with a dot at the end of its name, brings its open session to the front instead of opening a second one. A question before connecting shows one way to say no instead of two. (#381)
- **A stuck session gives way.** A viewer that knocks while the session in place has been silent for 30 seconds now gets in, even when that session cannot end by itself. The old session is stopped: none of its input, clipboard, chat or files reach the new one, and keys it held down are released. History says the viewer stopped answering. (#363)
- **A viewer that is gone is let go.** The host now ends a session by itself when nothing at all has come from the viewer for 30 seconds, and History says the viewer stopped answering, so the host's window no longer shows a gone viewer as connected. A quiet viewer that is still there is never ended. (#359)
- **A session that ignores Disconnect can be ended.** When a session's window has not closed 5 seconds after **Disconnect** in TideDesk's window, its line says **Not responding** and has **End session**, which ends only that session. (#380)

### Files

- **Windows warns before a received program runs.** A file received by the viewer or the host, alone or in a folder, is marked as downloaded from the internet, as a browser marks a download. Windows then asks before running it. On a drive that cannot hold the mark (FAT, exFAT, some network shares) the file is saved unmarked, as browsers do. (part of #214)
- **Received names cannot disguise a file.** Characters that change how a name reads are left out of the name a received file or folder is saved under. A file whose name was made to show as `photoexe.jpg` is saved as `photogpj.exe`, which is what it is. (part of #214)
- **Size limits.** Each side refuses a file larger than the largest file it takes: a new setting under **Allow files**, 4 GB unless you change it. A file that would leave the disk less than a tenth of its free space is refused too. At most eight files of a session are on their way at once; the next one waits its turn and can be cancelled while it waits. An older release on the other side shows these refusals in English. (part of #214)
- **No settings, no files.** When Viewer Settings cannot be read, the viewer refuses files from the host instead of taking them all. The host hears that the viewer does not accept files. (part of #214)
- **A file never replaces another of the same name**, also on drives without hard links, such as FAT and exFAT. The later one is saved as "name (2)". (part of #214)
- **Folders whose names clash stay apart.** Received folders whose names come out the same once saved, such as `a?b` and `a*b`, or `Docs` and `docs`, used to share one folder. The second is now numbered, as a folder sent on its own is. (#296)
- **After a session ends**, a file dropped on its window is refused with "Could not send ‹name›: the session ended". A file cut off by the end no longer adds a notice on top of "Session ended", and a `send` from a script says the session ended instead of reporting success. (#366)
- **Folders of small files go faster.** Up to eight small files of a folder are on their way at once; a file over 8 MiB still goes alone. The picture, input and sound stay ahead. With v0.1.0-alpha.16 or v0.1.0-alpha.17 on the other side, a folder goes one file at a time, as before. (#362)
- **Folders never follow links.** A folder sent or received is walked without following links or junctions, so one swapped in while the folder is on its way cannot send a file from outside the folder or write outside the folder being received: it is refused with "a link or junction is not followed". A redirected Downloads folder still receives, and OneDrive and other cloud files still go. (#295)
- **Limits for a whole session.** A session receives at most 1 TiB. A file in a folder that grew after the folder was listed is skipped, with "the file changed after the folder was listed", and the files after it arrive whole. A file that has not moved for two minutes stops at both ends with a reason; waiting its turn does not count. (#297)
- **The received-files folder is named as Windows names it.** In each language, the host's page and the Files window name the Downloads folder as Explorer does, such as Descargas or Téléchargements. (#271)

### Clipboard

- **Asked once for each computer.** Before it shares the clipboard with a host, the viewer asks "Share your clipboard with ‹computer›?". Until you say yes, its title says "Clipboard off for this computer". A no is remembered: the clipboard shortcut, or turning sharing on in Settings, asks again, and Settings can forget every answer. (#223)
- **Shared when the session's window is in front.** What you copy is shared only while the session's window is in front. A copy made in another window goes when you come back, the last one only. This is a new option, on by default. (#223)
- **Password managers' copies stay on your computer.** On Windows, a copy its app marks as private, as password managers do, is never sent, by the viewer or the host. (#223)

### Access

- **A password cannot start or end with a space.** It could never be typed in, because the viewer trims what is typed. Setting one now says "Don't start or end the password with a space." (#413)
- **A computer met before waits three minutes at most.** After too many wrong codes or passwords from a computer the host has met before, it waits at most three minutes instead of up to an hour, so someone with a copy of its key cannot keep its owner out for long. Strangers keep the long wait. The host keeps count for at most 256 such computers; past that, a new one is counted by its address, as a stranger is. (#309)

### Security

- **Two libraries updated.** TideDesk now uses tokio 1.53.3, which fixes RUSTSEC-2026-0386, and clipboard-win 5.4.3, which replaces a withdrawn version and checks the bounds of copied web content. (#476)
- **Damaged signatures are refused.** A licence file or a pasted key whose signature holds characters that are not hex digits is now refused with "the signature is not readable", instead of stopping TideDesk. A saved computer's code that is not hex is ignored, as if none was saved. Sealed files and the session history take hex digits only too, and so do device IDs: one with a sign in it, such as `TD-+F2B-…`, is refused. (#452, #472, #475, #486)

### Problem reports

- **Errors that may carry the other computer's words are left out too.** A send or save error, or the reason the other computer gave for ending a session, shows in a report as "[error, may hold the other side's text]". The other computer can no longer fake where its text starts or ends in the log. (#315)
- **Logs stay in English.** Whatever language TideDesk shows, its log files are written in English, also the reasons a connection was refused or a session ended. The screen still follows the chosen language. (#428)

### Picture and sound

- **A fresh picture on a still screen.** When a viewer asks for a whole picture, after a decoder error or when the Android viewer comes back to a paused session, the host sends it at once, even if nothing on its screen changes. Before, the viewer waited for the next change. (#473)
- **The microphone stops at once.** Voice still queued when you turn the microphone off, or when the session ends, is dropped instead of sent. (#331)

### Android viewer

- **Leave for another app and come back.** Going to another app no longer ends the session: it is paused for three minutes, with a notification that says so and has **End**. At 2:30 it says the session ends in 30 seconds. Coming back carries on; nothing is decoded or played while paused. Back and **Disconnect** still end the session at once. (#319)
- **Notifications needed for the pause.** The app asks once for notifications, at the first session, on Android 13 and later. With notifications off, leaving ends the session as before: a pause nobody can see is not allowed. (#319)
- **Reconnect.** For up to 4 minutes 30 seconds after the first session with that code ends, the connect screen offers "Reconnect to ‹computer›" with the same code. The host still takes that code from this phone for 5 minutes after a dropped session. The code is held in memory only, never saved. If the host refuses it, type its current code. (#319)
- **The phone shows hosts a certificate of its own**, made on first use and kept in the app, so a host knows it again after a dropped session. (#319)
- **Sound on and off during a session.** When the computer sends sound, the session toolbar (under ☰) has a **Sound** button; off is quiet on the phone at once. Old sound no longer plays when sound comes back. (#524)
- **The Keyboard button closes the keyboard too.** Ctrl, Alt, Win and Shift held from the keys row are let go whenever the keyboard closes. (#320)
- **Forgotten computers go at once.** After **Forget all computers** in Settings, the connect screen no longer shows them. (#462)
- **Steadier when a session ends.** An update arriving just after the end no longer touches the closed session screen. (#344)

### Reliability

- **This computer keeps one identity.** When TideDesk sets aside identity files that do not match, it keeps every earlier copy, and never writes a new identity over files it could not move. A certificate or key that cannot be read stops the start instead of giving this computer a new identity. Two TideDesks starting at once end with one identity, and a plain copy of the host's key left beside the sealed one is removed. (#349, #350, #351)
- **Trusted viewers kept when two TideDesks save at once.** When the key that signs the list of trusted viewers could not be read, two TideDesk processes saving together could leave a list that trusted nobody. They now take turns and use the same new key. (#333)
- **Changes to trusted viewers are all kept.** The host's window and `--trust-viewer` or `--untrust-viewer` no longer drop each other's changes, and saves from several TideDesk programs take turns. A list that cannot be read is left as it is instead of being replaced by an empty one, and when a trust cannot be saved, that viewer is not trusted for the moment either. (#540, #544)
- **Two hosts on one settings folder leave each other's router port alone.** A host starting up no longer takes the router port another running host holds for a leftover from a crash. (#487)
- **The host's window opens on a first start.** With a new settings folder, it could stop at once with a font error. (#464)
- **Router ports cleaned up in more cases.** A port left open on the router after a crash is closed at the next start, even when port mapping is now off. A mapping whose answer was lost stays written down so it can be closed later. With no settings folder, TideDesk asks the router for nothing. A mapping with no lifetime, which a router reads as "remove", is never asked for. (#330, #336, #329)
- **No temporary files left behind** when saving a sealed file or the router record fails. (#334)

## Introduced in v0.1.0-alpha.17

### The same protocol as alpha.16

- **Still protocol v6.** This release speaks the same protocol as v0.1.0-alpha.16, so the two should connect. That has not been tried on two computers yet, so update both together, as before.

### Languages

- **TideDesk in eight languages.** **Settings**, **Language** offers English, Romanian, German, Spanish, French, Italian, Portuguese (Brazil) and Polish, each by its own name, besides the language Windows uses. The change applies at once, without a restart: the windows, the host's pages and Settings (**Licence** and **Organisation** included), the **Computers** page, History, the tray and the messages TideDesk shows. A session, chat or files window that is already open changes language when it opens again. Technical details in an error stay in English. (#244, #245, #246, #248, #249)

### Window

- **One size on every screen.** TideDesk's window keeps the same size in pixels when it moves between screens with different scaling. It is chosen at start-up to fit every screen, and changes only when you resize it or when a screen is too small for it. On a screen at a high scale, what the window shows is drawn bigger and scrolls inside it. Before, the window kept one size in points, so its size in pixels changed when it moved to a screen with another scale. (#435, #439)

### Connections

- **A device ID stays with the computer you met.** After the first connection by device ID, the viewer accepts only that computer's certificate for that ID. Another computer answering to the same ID is refused before the access code or password is used. (#219)
- **Why a silent session ended.** When the host ends a session it has heard nothing from for 30 seconds, the viewer now says "the host heard nothing from this viewer and ended the session" instead of "the connection was lost". (#364)
- **A certificate library updated for a security advisory.** TideDesk now uses rustls-webpki 0.103.16, which fixes RUSTSEC-2026-0382. (#454)

### Sessions

- **Recently connected keeps up.** With several sessions open, a computer is listed under **Recently connected** as soon as its session connects, and a computer saved by one session is no longer dropped when another session saves at the same moment. (#379, #418)
- **A damaged list of known computers is kept.** When `known_hosts.txt` cannot be read, TideDesk now says "reading known_hosts.txt" and remembers no new computer until the file is fixed or deleted. Before, it was silently replaced by a new list. (#418)
- **Closing TideDesk's window during a session** no longer makes a session stop with an internal error, and a session's end is reported once. (#382)

### Sharing

- **A better hint when sharing cannot start.** TideDesk says another TideDesk may be using the port only when the port is the problem. Otherwise it suggests starting TideDesk again, and sending a report from **History**, **Problems** if that keeps happening. (#348)

### Access

- **Codes typed in a terminal stay hidden.** `tidedesk view` asking for an access code or password, and `tidedesk host --set-password`, no longer show what is typed. (#357)

### Android viewer

- **The computer's sound.** The Android viewer plays the host's sound. **Sound from the computer** in its Settings turns it off; a change applies from the next session. (#451)
- **In the phone's language**, in the same eight languages. (#247, #248, #249)
- **Device IDs remembered.** Like the desktop viewer, it keeps the certificate it met for each device ID and refuses another. (#219)

## Introduced in v0.1.0-alpha.16

### Update both computers

- **v0.1.0-alpha.16 moved to protocol v6.** A new message lets the host tell the viewer about its own window (see **Input**), so both computers need this release. An older one is told which computer to update. (#395)

### Sessions

- **Several sessions at once.** Connect to several computers from one TideDesk: its window lists every open session with its status and a **Disconnect** for each, and each session has its own window. Connecting again to a computer that already has a session open brings that session's window to the front instead of opening a second one. TideDesk's window no longer minimises when a session starts. (#383)

### Input

- **Told when TideDesk's window on the host keeps your input out.** The host's own TideDesk window does not take the viewer's clicks and keys. Until now the viewer was not told: the first time it happens in a session, the viewer's title says "TideDesk's own window on the host does not take your clicks or keys". (#395)

## Introduced in v0.1.0-alpha.15

### Once, after updating

- **A new access code, and trusted viewers to trust again.** On Windows the access code is now kept sealed for your Windows account, and the list of trusted viewers carries a signature. A code or a list from an earlier release cannot be checked, so the host makes a new code once and trusts nobody from the old list. Each viewer signs in with the new code, and the person at the host presses **Trust this viewer** to trust it again. Going back to an earlier release changes the code once more, and so does coming back to this one. (#227)

### Files

- **See what is on its way.** Each file sent or received is listed with its size, how much has gone, the speed, and where it was saved, or why not. The host lists them on the Share tab, under the viewer, with **Clear** for the files that are done; **Open Downloads\TideDesk** sits beside **Send files**. The viewer shows them in a **Files** window, which opens by itself when a file starts going either way. (#196)
- **Cancel a file on its way.** Each file still going, or waiting its turn behind another, has **Cancel** in the list of files. Only that file stops; the other files and the session go on. The list then says where it was cancelled, and nothing of it is left in Downloads\TideDesk. (#200)
- **Send a folder.** Drop one on the viewer's window, or press **Send a folder** on the host: it arrives in Downloads\TideDesk with everything in it, listed as one line. Both computers need this release, as with every change to what the two computers tell each other: an older one says "protocol mismatch". (#201)
- **The sender sees the name the folder was saved under.** When the name is already taken there, the folder is saved as "Photos (2)", and the sender's list now says so. (#298)
- **Two files of the same name sent at the same moment both keep theirs.** Before, one could rarely replace the other, while both senders were told it arrived. The second is now saved as "name (2)". (#183)

### Input

- **Keyboard off, and all input off.** The viewer's keyboard now has a switch like the mouse: **Ctrl+Alt+K** (changeable) keeps keys on your computer, and **Ctrl+Alt+I** turns mouse and keyboard off together, or back on, so one press lets you only watch. The host decides too: **Settings**, **Live session permissions** has **Allow viewer keyboard control** next to the mouse one, and **Allow viewer input** over both. A key held when control goes off is released on the host. Keys and mouse that the host does not allow show in the viewer's title as "blocked by host". (#191)
- Both computers need this release for the keyboard switch: it changes what the two tell each other about input, so alpha.15 moved to protocol v5 and an older release says "protocol mismatch".
- **The host's TideDesk windows are the host's own.** They are on the shared screen, but the viewer's clicks and key presses no longer reach them. The person at the host uses them as before. (#210)

### Sound

- **Talk to the host.** The viewer's microphone can play on the host's speakers, so the person at the viewer can talk to the person at the host. It is off at both ends: **Ctrl+Alt+V** (changeable) or **Talk to the host** in the viewer's Settings, and **Play the viewer's microphone** in the host's **Live session permissions**. Nothing is captured until the host has agreed, and the viewer's title says when the microphone is on. The voice goes directly between the two computers, like the host's sound. (#192)
- **No echo.** The host's shared sound now leaves TideDesk's own playback out, so the viewer does not hear its own voice come back. This needs Windows 10 version 2004 or later on the host; older Windows shares the whole output as before.
- **Sound that stops during a session.** The host now tells the viewer when its sound stops, and the viewer goes on as in a session without sound, also when the sound stops with an error. The host's log says so too. Both computers need this release. (#267, #290)
- **A microphone that stops is shown off.** When the viewer's microphone cannot be opened, or stops during a session, the viewer turns it off and says why in the viewer's title: "Microphone off: it could not be opened" or "Microphone off: it stopped". Turn it on again with its switch. (#301)
- The Microsoft Store version asks once for the microphone, as Windows does for every app that uses one.

### Connections

- **Back in after the host locks.** When the host computer locked or went to the sign-in screen during a session, the viewer lost it, and the host then refused every new attempt with "host already has a viewer connected" until someone pressed Disconnect at the host. Now a viewer that has been silent for 30 seconds gives its place to the one that comes back, and a viewer whose session ended closes its connection at once. (#359)
- **Sharing repairs its own keys.** After an older TideDesk copy had run on the same computer, sharing could stop starting with a "keys may not be consistent" error. TideDesk now repairs this itself and keeps this computer's identity when it can. Remove old TideDesk folders you no longer use: an old copy started again gives this computer a new ID. (#347)
- **Another TideDesk computer behind the host's router no longer gets in the way.** Over the internet, the viewer tries a few ports near the host's, and another TideDesk computer there could answer in the host's place. The viewer then waited 20 seconds or stopped at that computer's fingerprint. It now checks the computer that answered, and goes to the host's own address when it is not the host. It then keeps that address open while the connection starts, and a connection by device ID also tries the host's own address before giving up. (#237, #260)
- **A host met before at another address is asked about.** Over the internet, a host known only by another address is no longer trusted silently: TideDesk asks once, and remembers the answer. Two computers behind one router are no longer taken for each other without asking, and no password or code is sent before the host is confirmed. From a script with no terminal, such a host is refused until it is given with `--fingerprint`. (#259, #289)
- **Router ports are never opened for good.** TideDesk never asks a router to keep its port open permanently: a router that can only do that gets no mapping, and a port left open after a crash is closed at the next start, or ends by itself when its time runs out. (#225)
- **Steadier when strangers knock.** A computer that connects to the host but has not given the access code or password can open only the one connection it needs to sign in until it does, so many of them at once use far less of the host's memory. Files and sound start as before once the viewer is let in. The host also takes fewer such connections at once and gives each less memory until it signs in. Computers that came in before still get through. (#213, #279)

### Access

- **A typed code or password is hidden.** In the viewer, an access code or password shows as dots while it is typed, both to connect and for a saved computer: tick **Show** under the field to see it. The host's fields for a new password have **Show password**. (#355)
- **The saved password works only from a computer that connected before.** The host now checks this itself: a computer that never came in with the access code or as a trusted viewer is told to use the access code once. The host starts its list with this release, so every computer, trusted viewers included (see **Once, after updating**), uses the code once more before the password works for it again. Where an administrator has turned the access code off, the password works as before. (#211)
- **Disconnect means gone.** When you press **Disconnect** (or **Disconnect viewer** in the tray), turn off **Accept new connections**, or quit, the code that viewer used stops working at once. After a dropped connection the old code still works for five minutes from the first drop, but now only for the viewer that was connected, so nobody else can use it. The Android viewer shows no certificate yet, so after a dropped connection it needs the new code. (#209)
- **Guessing from many computers slows down instead of locking you out.** A wrong access code or password counts from the moment it is tried, so many tries at once from one address get no further than a few. When many addresses guess at once, each try waits its turn instead of the host turning your own computers away, and computers that came in before, by their certificate or from an address used in the last month, never wait. A computer that came in before is counted by its certificate, so another one at the same internet address cannot lock it out. (#212, #277)
- **Libraries only from Windows' own folder.** TideDesk loads the system's libraries only from Windows' System32 folder, so a file placed next to it cannot be run in its place. (#227)

### Problem reports

- **Reports leave out who and where.** A report sent with **Send to TideDesk** no longer carries the other computer's name, the names of files sent or received, or full internet addresses: only the first part of an address is kept. (#226)

### Android viewer

- **Steadier sessions.** Leaving a session no longer closes the app now and then. Switching between light and dark mode during a session now ends the session instead of closing the app. (#224, #310)

### Chat and names

- **Names read as they are.** Hidden characters that change how the other computer's name reads are left out, and a name is at most 64 characters. They are left out of chat messages too, and of the names of files on the host's list. The chat keeps its last 500 messages and leaves out any sent faster than ten a second, and TideDesk's log file now stays small while TideDesk runs, not only when it starts. (#216)

## Introduced in v0.1.0-alpha.14

### TideDesk Solo: a licence for work, activated in Settings

- **Settings, Licence.** TideDesk Solo (€99 a year or €11.90 a month, bought at https://tidedesk.app/pricing/) comes as a licence key that starts with `AL-`. Paste it under **Settings**, **Licence** and press **Activate**: this computer asks TideDesk's licence service, which signs its answer, and the licence is saved on this computer. About then shows **SOLO**, business use is licensed, the session history shows every session with search and a CSV export, and a company-managed computer is licensed for work.
- **Up to 5 of your computers.** The page shows how many are in use. **Deactivate this computer** frees its place; so does **Free this place** on your licences page at https://tidedesk.app/licence/, which lists the computers and signs you in by an emailed link. Setting up the first 5 places is free; after that, activating on another computer is a move, allowed once every 7 days, and a computer that has not checked in for 45 days frees its place by itself.
- **Checked weekly, works offline.** The saved licence holds for 30 days, and TideDesk checks it again about once a week while sharing runs. A cancelled or refunded licence lapses at the next check; a computer that stays offline keeps working until its saved licence runs out.
- **Switch to yearly** from a monthly licence: **Settings**, **Licence**, **Switch to yearly…**, then **Confirm the switch**. Nothing is charged at the switch; the yearly price is charged at the end of the current month. Within 45 days of buying monthly, the switch gives the months already paid plus 14 more for the price of 12.
- **What is sent:** the licence key, this computer's public key and name, and the time, signed with a key sealed for this Windows account. Nothing about your sessions. See https://tidedesk.app/privacy/.
- The licence text pasted under About in earlier releases still works as before.

### Viewing

- Game Boost's text in Settings, Viewing no longer says "Software encoding".

## Known issues

- On a Windows viewer connected to an Ubuntu Wayland host, the session window can show multiple cursor indicators trailing one another during movement. The Ubuntu display itself shows a single cursor.

- Automation tools that mark every key as an extended one (Python's `uiautomation`) send some letters with Ctrl or Alt as media keys: Ctrl+Alt+C turns the host's volume down. (#66)
- This release connects to hosts on v0.1.0-alpha.16 or later. An access code for an older host this viewer has not checked before needs the host updated first.
- The setup program installs into your own user folder, so Windows' administrator prompt does not guard the settings there. To have it, put tidedesk.exe from the ZIP in a folder such as Program Files.
- Ctrl+Alt+T does not bring an open chat window to the front.
- The Android viewer is experimental: it types only what a US keyboard can, and signs in with the access code only. An Android viewer needs a build from v0.1.0-alpha.16 or later: earlier ones speak an older protocol, and the host says "protocol mismatch". Its settings can be changed only between sessions. Back ends the session. Leaving it for another app pauses it for up to three minutes when its notification can show; otherwise it ends at once.
- A Solo licence key activates on v0.1.0-alpha.14 and later. Earlier releases take only a licence text under About.
- A saved password set before this release must be set again once (see **After updating**).
- **Sharper enlargement** in Viewer Settings has no effect yet.
- On a Linux host with Wayland, a full-screen program drawn by the graphics card can freeze the viewer's picture until it leaves full screen (seen on GNOME). In a maximized window it is fine.
- Reconnecting by itself, files that continue, and pasted files are new. They pass their automated tests; not every path has been tried between two computers.
- Several sessions as tabs are new: taking a session out into its own window and putting it back have not been tried on screen with two computers.
- On company computers, the time of a session whose tab is hidden still counts towards the month's hours.
- Protected settings have not been tried in the Microsoft Store version. Some ways to keep access still bypass them, such as an older TideDesk copy on the same computer.
- The microphone uses the viewer's default microphone and the host's default speakers; neither can be chosen in TideDesk yet. The Android viewer does not send a voice.

## Good to know

A device ID also works on the same local network, even without the internet: the viewer asks its own network too, and the host answers directly. Two computers behind one router also find each other through the host's local addresses, which it gives the connection service sealed with its access code. The host encodes video on the graphics card where it has an H.264 encoder (AMD, Intel or NVIDIA) and falls back to Windows' software encoder by itself.

**Keep host and viewer on the same release.** This build uses protocol v12 and still connects to releases on v7 (v0.1.0-alpha.18) and v6 (v0.1.0-alpha.16 and v0.1.0-alpha.17). To a host on one of those that it has not checked before (by an earlier connection, its device ID or its fingerprint), a viewer on this build does not prove an access code and asks for TideDesk to be updated there. Releases before those say which computer to update, or "protocol mismatch". Update both computers together. (#370, #459, #218)

Experimental direct internet connections, computer to computer, with no relay. The host shows its internet address, learned from public STUN servers (can be turned off in Host Settings, Internet). In the viewer, tick "Over the internet", connect to that address, and give the viewer's address to the person at the host, who types it under "Viewer on another network" and presses Open. Both computers then open a path through their routers and the session runs directly between them. Behind a symmetric NAT (common on mobile data) on one side, TideDesk guesses the next ports and usually gets through; with one on both sides, let the host's router open its port (Settings, Network) or use a VPN. Hosts whose router opened the port, or with a forwarded port, connect without the manual step.

Also experimental: connect by device ID. A viewer types the host's device ID instead of anyone typing internet addresses, and headless hosts can be reached too. Hosts register with TideDesk's connection service unless that is turned off in Host Settings; it only introduces the two computers and never carries the session. What it sees is in the privacy notes of the code signing policy.

[Internet access](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/internet-access.md) and [design notes](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/design/nat-traversal.md)

Experimental Game Boost, in Viewer Settings or with Ctrl+Alt+G (customizable), switches live without reconnecting: a 60 FPS target, a smaller pending decode queue and lower audio buffering. Turning Boost off restores the desktop profile. Actual FPS depends on both PCs and the connection; host resolution, bitrate and sharing permissions are unchanged.

[Game Boost usage and limitations](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/game-boost.md)

Keyboard and desktop/absolute mouse input only. Relative game-camera input, controllers and USB forwarding are not implemented. The viewer decodes on the processor. The host's sound plays on the viewer, and with Talk to the host the viewer's microphone plays on the host; no additional driver is needed.

The viewer remembers each host's window location and monitor. Sessions start at the host's native pixel size and shrink proportionally only when needed to fit the available screen. Neither display resolution is changed. Optional two-way text clipboard sharing, customizable clipboard and mouse shortcuts, safe mouse handoff, and separate host and viewer cursor indicators are included.

[Clipboard and mouse controls](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/interaction-controls.md)

No Microsoft Visual C++ Redistributable is needed, and third-party license notices are in the licenses folder.

Alpha validation: automated checks pass; not every feature has been tried on two computers, or on several real monitors.

One viewer at a time. On Windows, allow the host through Windows Firewall on private networks.

[Code signing policy](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/code-signing-policy.md) and [terms of use](https://github.com/cristiangirlea/tidedesk/blob/v@VERSION@/docs/terms-of-use.md), which a new installation asks to accept before it shares anything.

SHA-256:

~~~text
@HASHES@
~~~
