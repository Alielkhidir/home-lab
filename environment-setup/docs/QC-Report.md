# Quality-Control Report (Screenshots 1-54)

Checks were run on the finished repository. Automated checks cover files, images, links, and text patterns. Visual review covers redaction and annotation quality. Anything that could not be verified is listed explicitly at the end.

## Results

| Check | Result |
|---|---|
| Originals are byte-identical to the screenshots as captured | Pass (54 of 54) |
| Enhanced copies exist for every screenshot, with the exact original file name | Pass (54 of 54) |
| No enhanced image is smaller than its original | Pass |
| Image width unchanged | Pass, except screenshots 26, 27, 28, 29, 36, 37, 38, 40, 42, 52, and 53, which carry a 28 px gutter on the right to hold annotation badges |
| Height | Annotated images are taller by the height of their caption strip (by design) |
| Redaction areas: every rectangle is a solid bar in the final enhanced image | Pass. 50 rectangles checked by pixel comparison against the redacted version: no pixel inside any redaction area differs from the bar except annotation colours (frames, badges, labels) |
| Relative links and heading anchors in the Markdown files | Pass (218 links, 0 broken) |
| Every screenshot embedded in the documentation | Pass (54 of 54, each once, across documents 01 to 03) |
| Screenshot order preserved in the documentation | Pass (headings run 1 to 54) |
| Scan of all Markdown files for e-mail addresses, MAC addresses, long digit strings, secret-shaped tokens, and known sensitive words | Pass (no matches). The scan also checks for MAC-derived IPv6 fragments and the personal strings redacted in screenshots 33 and 53 |

## Visual review

Every enhanced screenshot was compared with its redacted version and its original at full size.

- **Redaction.** Passwords, password dots, sudo prompt asterisks, MAC addresses, MAC-derived IPv6 fields, Machine ID and Boot ID, one address from my own network, the browser tabs and bookmarks, and the stale notification panel are covered with solid bars (not blur). The Wazuh tab and the `localhost:8443` address bar remain visible in screenshot 33 because they are part of the evidence.
- **Commands and outputs.** No command text or output was edited, rewritten, or redrawn. Only bars and annotations (blue frames, numbered badges, a caption strip below the image) were added.
- **Readability.** Annotation frames and badges sit on empty space or on the frame of the line they mark. In captures where text runs to the right edge, badges sit in an added gutter instead of on the text.

## Problems found and corrected during review

| Problem | Where | Correction |
|---|---|---|
| A redaction bar landed on the wrong line, leaving a MAC-derived IPv6 field uncovered in the banner | 18 | Moved to the correct line and re-verified |
| First characters of the generated password still visible beside the bar | 28 | Bar widened |
| A stray red pixel from a hand-drawn scribble remained next to the bar | 36 | Replaced with a wider solid bar |
| A leftover pixel at the edge of the password bars | 3 | Bars widened |
| Several annotation frames were too narrow or one line off, and some badges covered text or neighbouring icons | 19, 20, 21, 22, 23, 26, 27 | Frames and badges repositioned and re-checked |
| The redaction log printed the address that was redacted | `Redaction-Log.md` | Value removed |
| A draft sentence said I kept a copy of the generated password, which no screenshot supports | Doc 02 | Rewritten to what is evidenced |
| A draft sentence implied the VM was rebooted to test service persistence | Doc 02 | Rewritten as "not shown" |
| A frame in screenshot 52 sat two lines above the install command it describes | 52 | Frame moved to the right lines and re-checked |
| The first draft of the screenshot 44 annotations could not be placed from memory: IPv6 values on both machines, in tiny terminal text, needed zoomed crops to locate | 44 | Located on zoomed crops, covered, and re-verified |
| Documents 01 and 02 still described the host-only path as unproven and the Windows stage as future | Docs 01, 02 | Updated to point to document 03, which shows the host-only address working from the Windows VM and the Windows host |
| Two phrases in document 03 attributed intentions to me that the screenshots do not show (a "deliberate" naming convention, and why an IP address was used) | Doc 03 | Reworded |
| Statements in document 01 that depended on evidence not in the numbered set (a dashboard log) or that were now superseded (BIOS versus UEFI, RAM increase) | Doc 01 | Updated to cite screenshots 22, 24, and 25 |

## Technical review

- **Command explanations** were checked against what each screenshot shows. Command options read as typed, including two typing mistakes (`-s0` in screenshot 22 and `-fl` in screenshot 26), are documented as they appear.
- **Wazuh terminology** (indexer, server/manager, Filebeat, dashboard, agent) is used consistently. Wazuh's recommended resources (4 vCPUs, 8 GiB RAM, 50 GB for 1 to 25 agents) were checked against the Wazuh quickstart documentation.
- **Completed versus future work.** The Windows VM, the Wazuh agent, Sysmon, and event forwarding are described only as planned and are labelled "not started" in the README, the architecture document, and document 02.

## Items that could not be verified (and are flagged as such in the text)

1. **No automatic text recognition was available.** Redaction was checked visually and by pixel comparison, not by reading the images with OCR.
2. **`-s0` versus `-sO`** in screenshot 22 is read from a small glyph; the consequence is supported by the later screenshot but is still an inference.
3. **Why the first `ls` in screenshot 26 failed** although a file with a 22:47 time-stamp exists in the next listing is unexplained.
4. **Guest Additions and the shared clipboard** (screenshot 21): only the menu bar is captured, so completion is not evidenced.
5. **Restarting services after the password change** and logging in with the new password are not captured, and are not claimed.
6. **Indexer and manager status** in screenshot 29 is not visible and the command line is not visible; screenshot 45 shows both services but also without the command line.
7. **Why the host-only address stopped failing from the Windows host** (screenshot 53, after earlier failed pings) is not captured.
8. **What looked different in screenshot 44** (the file name says the two configurations looked different) is not recorded; the capture shows consistent addresses.
9. **Whether the Ubuntu server was restarted between screenshots 44 and 45** is inferred from the service start times, not shown.
10. **The Windows time zone (UTC+2)** is derived from two clocks, not read from a setting.
11. **The agent's name, version, and last keep-alive** are not visible; only the Agents summary (Active 1, Disconnected 0) is. The identification as `win-endpoint-agent` rests on it being the only agent deployed.
12. **Completion of the Windows VM snapshot** (screenshot 54 shows 61%) and the date of the Ubuntu "Snapshot 1" are not shown.
13. **The Windows installation** (between screenshots 42 and 44) and the 13 minutes between screenshots 51 and 52 are not captured.
14. **Host RAM** (about 20 GB) is inferred from the VirtualBox memory slider limit.
15. **Expiry of the Windows evaluation edition** was not checked.

## Residual risks before publishing

- The original screenshots contain readable credentials. They are kept private and are not part of this repository, which holds only the sanitized copies in `screenshots/`.
- The `admin` password I chose appeared in an original screenshot, and the Windows account password was visible as dots; rotate the dashboard password before the lab holds real data.
- Online snapshots of the Windows VM include its memory; do not publish snapshot files.
- The forwarded dashboard port is bound to all host addresses; restrict it to 127.0.0.1.
