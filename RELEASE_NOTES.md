# DIALRCON release notes

> Remote Console: the console of your BBS, live, from wherever you are
>
> By Marc (Dialsoft) and Claude (Anthropic AI). After Remote Console 1.10 by
> Sirius Software (Robert A. Rose and R. Struempf, 1992 to 1993), which did
> this for The Major BBS 6. None of its code is used.

Newest first. Each `## vX.Y.Z` section becomes a GitHub release (zip + Setup.exe)
and is shipped inside the package as DIALRCON\DIALRCON.RLN.

## v0.9.2 (2026-12-26) First test version

> Log on from anywhere, see the BBS's own console and press its keys

The console
- Shows the console of The Major BBS v10 live, in its own colors, and sends
  it your keys: letters, arrows, F1 to F10, Alt, Ctrl, Tab and Esc.
- Sends only what changes, up to 8 times a second (1 to 20), so slow lines
  work too.
- Fits terminals with 25 and with 24 rows. On 24, the row with the cursor is
  always shown.
- **F12** or **Ctrl-]** opens a small menu: leave, redraw, and function and Alt
  keys for terminals that have none.
- One caller works the console; up to three more can watch, hands off.

Who gets in
- **Switched off until you switch it on.**
- Its own key, `DIALRCON`, not the SYSOP key. Watching can have another key.
- Before it opens, it asks for a DIAL2FA code (DIAL2FA 1.0.1 or later), or for
  the password. Three wrong answers close it to that account for five minutes.
- Warns callers who are not on an encrypted (SSH) connection, or refuses them.
- Closes after 15 minutes without a key, and at once when the line drops or
  the key is taken away.
- Who opened it, from where, and for how long goes in the Audit Trail and in a
  list on the page. The keys you press are never written down.

Good to know
- Ctrl-S and Ctrl-C are never passed on. On newer Windows, Ctrl-S halts a
  console window, and the BBS would stop with it.
- Tested on a simulated BBS, on a real version 10 board under Wine (Linux), and
  its key presses on Windows Server 2022 and 2025. Not yet on a BBS on a real
  Windows PC. Under Wine, arrow and function keys arrived only once another key
  followed; the Windows tests did not show that.
- 0.9.1 was an internal build. Against it, 0.9.2 only has the empty lines back
  in its messages and says "hung up" in the list of users.
