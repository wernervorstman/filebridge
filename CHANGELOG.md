# Changelog

What changed in each FileBridge version. The section of a version is also the text of its GitHub release
and of the update notice in the app, so keep it short and written for users.

## 1.3.12
- Deleting on the server no longer freezes FileBridge. It now runs in the queue on its own connection, with progress and a Cancel button, and you can keep browsing meanwhile. Folders with thousands of files used to block everything until the last file was gone.
- If the connection drops while deleting, FileBridge reconnects and carries on.

## 1.3.11
- Transfers to the same server now share its connection limit (Site Manager → Max. connections, 3 by default), also when two jobs run at once or two sites are on the same server. Too many connections at once made hosting firewalls block your IP address for a while.
- FileBridge no longer freezes while it reconnects to a server that doesn't answer.
- When a server refuses the connection, FileBridge now says it has probably blocked your IP address for a while, and what to do.

## 1.3.10
- Delete: the items disappear from the list right away, instead of only when the server has finished.
- The file lists keep the place you scrolled to when you tick a box or when the list is refreshed.

## 1.3.9
- When the server closes the FTP connection, the queue no longer freezes (and the next zips no longer wait forever).
- A transfer whose connections were all closed by the server now fails with a clear message, instead of reporting "done" while files were left out.

## 1.3.8
- Extract several zips at once: select them and choose Upload & extract (or Extract here). They are extracted one after the other, sorted by name, so the newest update is applied last.

## 1.3.7
- Queue: the speed shown is that of the last 10 seconds. It used to be the average since the start, which stayed very low for the rest of a transfer after a pause (the Mac asleep, another network, a time-out).

## 1.3.6
- Transfers: when a file is tried again after a time-out, its bytes are no longer counted twice, so the progress no longer runs past 100% (like "212 MB / 173 MB").

## 1.3.5
- Extract a zip that is on the server: FileBridge no longer downloads the whole zip just to show what is in it. It reads only the zip's table of contents, over a connection of its own, so the rest of the app keeps working.

## 1.3.3
- FTP: deleting a folder no longer gets stuck when the server refuses to list it ("550 … cannot be listed"). FileBridge then lists it the older way, or removes it as it is.

## 1.3.2
- Extract zip: the zip is only deleted afterwards when every file was extracted; otherwise it stays, so you can try again.
- The same zip can't be extracted twice at the same time any more.
- Log: show only errors, warnings, done or info lines, and search the log.

## 1.3.1
- New FileBridge app icon: two slender green arrows, one each way, sunk into a white icon with a thin green frame.
- The logo in the app shows the same two arrows.

## 1.3.0
- FileBridge is now available in **English, Dutch and Spanish**: switch with the flags at the top right.
- A **user manual** with pictures in all three languages: **Manual** at the bottom of the window, or Settings → User manual.
- **Settings** has a new look with tabs (General, Filters, Transfers, View/Edit, User manual), behind the gear at the top right.
- The synchronized browsing button is now the **⇄** icon, so the top bar fits on one line.
- A file that times out or loses its connection is tried again automatically on a fresh connection (up to 3 times).
- Extract zip shows the whole contents of the zip (scroll through it), and dialogs never get taller than the window.
- **What went wrong?** in the queue shows every file that failed, with the server's reply and a plain explanation.
- FileBridge keeps a log file (`~/.filebridge/filebridge.log`), so a problem can be looked up after closing.

## 1.2.8
- The update notice now also checks while FileBridge stays open, and tells you once what is new in a version.
- Compare & sync: click a label such as "Only on server" to tick all those files, then **Upload checked** or
  **Download checked** transfers them right away.
- Select type: shows only the files of the chosen types ("show all" at the bottom brings the rest back).
- Only the checkbox selects a file; clicking a name no longer changes the selection.
- Scrollbars are always visible when a list is longer than the window.

## 1.2.7
- Footer shows "by DataLore".

## 1.2.6
- Fixed: "Update available" never appeared in the packaged app. Versions up to 1.2.5 can't see updates;
  download the new version once by hand.

## 1.2.5
- Site Manager: **Test connection** checks server name, port, encryption and login step by step.
- Hint for the right FTP username on Plesk, DirectAdmin and cPanel hosting.
- Optional switch to SFTP when FTP is blocked on your network (Site Manager → Advanced).
- Clearer messages when FTP times out or a login is refused.

## 1.2.4
- macOS app is signed with a Developer ID and notarized by Apple.
- The power button stays top right in a narrow window.

## 1.2.3
- Windows app is signed by DataLore.
- Power button to close FileBridge, and the server's own reply when a login fails.
