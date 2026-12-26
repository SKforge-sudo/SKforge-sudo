<p align="center">
  <a href="https://skforgestudio.com"><img src="https://skforgestudio.com/favicon-512.png" width="88" alt="SK Forge Studio"></a>
</p>
<h1 align="center">SANDY · SK Forge Studio</h1>
<p align="center"><strong>Founder, Developer &amp; Code Author</strong><br>Independent software. Built with purpose.</p>
<p align="center">
  <a href="https://skforgestudio.com">Website</a> ·
  <a href="https://skforgestudio.com/apps">Software collection</a> ·
  <a href="https://github.com/SKforge-sudo/sk-forge-releases/releases">Official downloads</a> ·
  <a href="https://skforgestudio.com/contact">Contact</a>
</p>

---

### The studio

I build Android apps and Windows software under **SK Forge Studio**. My work spans practical camera tools, desktop audio software and Android privacy tools.

### Selected software

| Product | Platform | Explore |
| :--- | :--- | :--- |
| **CAPTORA – Timestamp Camera** | Android · Engineering preview | [Camera workspace](https://skforgestudio.com/captora) · [Release notes](https://github.com/SKforge-sudo/sk-forge-releases/releases/tag/captora-v0.2.1) |
| **S FX** | Windows x64 | [Software page](https://skforgestudio.com/app?slug=s-fx-f4f00471) · [Releases](https://github.com/SKforge-sudo/sk-forge-releases/releases/tag/s-fx-v1.10.7) |
| **Shadow Tor** | Android · Release candidate | [Preview details](https://skforgestudio.com/app?slug=shadow-tor-vpn-preview-7fc7e4e4) · [Release notes](https://github.com/SKforge-sudo/sk-forge-releases/releases/tag/shadow-tor-v1.3.2-rc1) |

<p align="center">
  <img src="assets/forensics-banner.png" width="720" alt="SK Forge Studio fair-play forensic tools: AEGIS X NG and MatchTrace. Consent first, read-only, locked evidence, human review. Not for public use, staff use only. Licensing only for government bodies, police investigation units and cyber-security departments.">
</p>

### Fair-play forensic tools

**AEGIS X NG** and **MatchTrace** are forensic scanners for Windows PCs and Android phones. They were built for post-match checks in competitive mobile-game tournaments and are run by SK Forge Studio for the **404: INTO THE VOID** community. They are not limited to gaming.

| Tool | What it checks | Access |
| :--- | :--- | :--- |
| **AEGIS X NG** | Windows PCs and Android emulators | Restricted · staff use only |
| **MatchTrace** | Android phones | Restricted · staff use only |

> **Not for public use. Staff use only.**
> Licensing is open only to government bodies, police investigation units and cyber-security departments.
> The tools are not offered for download and their source is not public.

#### Not only for gaming

<p align="center">
  <img src="assets/not-only-for-gaming.png" width="520" alt="Not only for gaming: tournament fair-play, which both tools are built and tuned for today; security triage of what ran, what was installed and what was switched off; authorised investigations by government, police investigation and cyber-security teams. Same terms for every use: consent, read-only, locked evidence.">
</p>

Both tools collect a general forensic record of a device: what ran, what was installed, downloaded and deleted, which protections were switched off, remote-access and debugging links, and network use. That record is useful well beyond tournaments, for example in security triage of a PC or phone and in authorised investigations.

Two honest notes. The rules that produce the verdict are tuned for game cheating today, so for other work the evidence record is read by an investigator. And the terms are the same for every use: the consent screen, read-only, locked evidence.

<p align="center">
  <img src="assets/how-a-check-works.png" width="520" alt="How a check works: 1 a one-time code from tournament staff, 2 the player reads what the scan reads and types YES, 3 a read-only scan on the device, 4 locked evidence with a seal saved on the device, 5 review by a person. A finding is not proof.">
</p>

#### Why is it private, and why is it not on sale?

<p align="center">
  <img src="assets/why-it-is-private.png" width="520" alt="Why it is private and not on sale: if a copy gets out, anyone can take it apart and study the checks; cheat makers build a bypass; fair players lose the protection because a clean result would stop meaning anything. So: no public download, no public sale, staff use only.">
</p>

We state our problem plainly.

- **Bypass.** If the checks were public, cheat makers would read them and change their tools to slip past.
- **Leak.** Every copy that leaves our hands is a copy that can leak, and one leaked copy is enough for the checks to be studied.
- **Result.** A check that can be slipped past protects nobody, and a clean result would stop meaning anything for honest players.

That is why there is no public download, why the source is closed, and why the tools have not been sold to anyone so far. Licensing is open only to government bodies, police investigation units and cyber-security departments, under an agreement that keeps the copy under control.

What a player needs in order to decide is public, here and on the screen before every scan: what a scan reads, what it never reads, where the result goes and who can open it. A scan does not start until the player has read that screen and typed YES.

#### Is AEGIS X NG or MatchTrace malware?

No. This is what a scan does on a device, in plain words.

<p align="center">
  <img src="assets/what-a-scan-reads.png" width="520" alt="What a scan reads: programs, drivers and services; records of what ran before; program, archive and script files (name, size, date, fingerprint, download link); security settings and event logs; network use (VPN, proxy, live connections, site names looked up lately); browser (download list, extensions, cheat-named site addresses); devices and hardware; emulator and game files; memory of running programs (searched, not copied). What it never reads: photos, messages, contacts, passwords, documents.">
</p>

**How it runs**

- It starts only with a one-time code from tournament staff, and only after you type YES. Saying no is your right; what a refusal means for a match is decided by the tournament's rules, not by the tool.
- It is not installed as a program, adds nothing to start-up and does not run again by itself.
- It is read-only: it changes no Windows or Android setting and deletes nothing but its own files.
- On Windows it asks to run as Administrator; without that the scan is partial. During the scan it downloads helper tools into a temporary folder (open-source forensic tools and a copy of Python) and removes them, and itself, at the end.
- On Android it runs inside the Termux app over Android's Wireless debugging, which you switch on for the scan and can switch off afterwards. If Python and adb are missing in Termux it installs them, and those stay. The scanner removes itself. For a live check it opens the game for two minutes.
- The Windows scanner is not code-signed yet, so Windows or an antivirus may show a warning.

**What it reads that you may care about**

- **Sites.** From the browser: only addresses of cheat-named sites and bare IP addresses. Other sites are counted, never listed. Windows also keeps a short list of site names it looked up lately; that list is recorded in full, as names only (no page address, no time). On Android the browser history is not read.
- **Open browser windows** are counted. A title is recorded only for a private window or a window with a cheat word in its title.
- **Files.** Names, sizes, dates and fingerprints of program, archive and script files, also downloaded and deleted ones. Program and script files are checked for what they are built to do. Nothing is copied out of them.
- **Hardware.** Serial numbers, and USB, Bluetooth and display devices that were connected.
- **Memory.** Some checks search the memory of running programs for program names and for code that has no file. Only the finding is kept. A deep scan, only when that scan type is chosen, saves the whole memory to a temporary file on the PC, checks it there and deletes it; the memory-reading driver it loads for that is removed afterwards. The memory file is never copied or uploaded.
- **Never read:** photos, messages, contacts, passwords, documents.

The picture is the short version. The full list is shown on the screen before every scan.

#### Where does the data go?

<p align="center">
  <img src="assets/where-your-data-goes.png" width="520" alt="Where your data goes: the scan runs on your device and the locked file is saved there; you send the locked file to tournament staff yourself; only the fair-play team holds the key that opens it. The server gets a result code and a few scan facts, never the evidence file.">
</p>

The scanner does not upload the evidence. The locked file stays on your device and you send it to tournament staff yourself. The server receives only:

- **AEGIS X NG:** the result code (seal), the case number, the tool version, the scan type and the number of findings. No name.
- **MatchTrace:** the result code, the verdict, the name you typed and a fingerprint of the phone (not its number or accounts). To compare with other checked phones it also sends fingerprints and names of side-loaded apps, fingerprints of the game's own program files and the game account numbers found in the game folder. The server answers with counts only.

The scanner also downloads from the server: its own files, the analysis rules and fingerprints of files confirmed as cheat tools in earlier cases. In a deep scan a Windows symbol file is fetched from Microsoft.

#### Honest limits

- A finding is a reason to review, not proof of cheating. A person reviews every result before any decision.
- No tool sees everything. A clean scan means nothing was found in the records that existed at the time of the scan.

Official information: [forensic.skforgestudio.com](https://forensic.skforgestudio.com) · [Contact](https://skforgestudio.com/contact)

### Development focus

- **Android:** Kotlin, Jetpack Compose, Material 3 and CameraX.
- **Product craft:** clear interfaces, useful workflows and maintainable software.
- **Release clarity:** versioned downloads, scoped test results and documented limitations.

Preview and release-candidate labels matter: check each product’s release notes for testing status, requirements and known limitations.

### Official channels

[About the founder](https://skforgestudio.com/about) · [Product support](https://skforgestudio.com/contact) · [Release archive](https://github.com/SKforge-sudo/sk-forge-releases/releases)

This profile repository contains public introduction material only. Product source code and signing credentials are not included here.
