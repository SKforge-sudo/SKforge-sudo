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
  <img src="assets/forensics-banner.png" width="720" alt="SK Forge Studio fair-play forensic tools: AEGIS X NG and MatchTrace. Consent first, read-only, locked evidence, human review.">
</p>

### Fair-play forensic tools

**AEGIS X NG** and **MatchTrace** are post-match forensic scanners for competitive mobile-game tournaments (Free Fire and similar titles). They are built and run by SK Forge Studio for the **404: INTO THE VOID** community.

| Tool | What it checks | Access |
| :--- | :--- | :--- |
| **AEGIS X NG** | Windows PCs and Android emulators after a match | Restricted · staff use only |
| **MatchTrace** | Android phones after a match | Restricted · staff use only |

> **Not for public use. Staff use only.**
> Licensing is considered only for government bodies, police and law-enforcement investigation units, and cyber-security departments.
> The tools are not offered for download and their source is not public.

<p align="center">
  <img src="assets/how-a-check-works.png" width="520" alt="How a check works: a one-time code from tournament staff, the player reads what is read and types YES, a read-only scan on the device, locked evidence with a seal, and review by a person.">
</p>

#### Why the source is private

If the checks were public, cheat makers would read them and change their tools to slip past. So the source code and the detailed rules stay private.

What is public is everything a player needs in order to decide: what a scan reads, what it never reads, where the result goes and who can open it. The same list is shown on the screen before every scan, and the scan does not start until the player types YES.

#### Is it safe? Is it malware?

<p align="center">
  <img src="assets/what-a-scan-reads.png" width="520" alt="What a scan reads: programs and drivers that run, Windows and Android records of what ran, names of downloaded and deleted program files, emulator and game files, security settings, which programs use the network, browser downloads, extensions and cheat-word site names. What it never reads: photos, messages, contacts, passwords, your documents.">
</p>

- It runs only when you start it with a one-time code from tournament staff, and only after you type YES.
- It is not installed. It does not add itself to start-up and does not run again by itself. When the scan ends it removes its own files.
- It is read-only: it changes no Windows or Android setting.
- It does not read photos, messages, contacts, passwords or your documents.
- On Windows, a deep scan (only when that scan type is chosen) checks the PC's memory on the PC itself with open-source tools. The temporary memory file is deleted and is never copied or uploaded.
- On Android, MatchTrace runs inside the Termux app on the phone itself and uses Android's own debugging connection, which the player switches on for the scan and can switch off afterwards.
- The scanner is not code-signed yet, so Windows or an antivirus may show a warning. Code signing is on the roadmap.

#### Where your data goes

<p align="center">
  <img src="assets/where-your-data-goes.png" width="520" alt="Where your data goes: the scan runs on your device and the locked file is saved there, you send the locked file to tournament staff yourself, only the fair-play team holds the key that opens it. The server gets a result code and a few scan facts, never the evidence file.">
</p>

The scanner does not upload the evidence. The locked file stays on your device and you send it to tournament staff yourself. The server receives only:

- **AEGIS X NG:** the result code (seal), the case number, the tool version, the scan type and the number of findings. No name.
- **MatchTrace:** the result code, the verdict, the name you typed and a fingerprint of the phone (not its number or accounts). To compare with other checked phones it also sends fingerprints and names of side-loaded apps, fingerprints of the game's own program files and the game account numbers found in the game folder. The server answers with counts only.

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
