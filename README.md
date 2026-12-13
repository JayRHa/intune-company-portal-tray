<!-- jr-brand:start -->
<p align="center">
  <a href="https://jannikreinhard.com/">
    <img src="https://raw.githubusercontent.com/JayRHa/.github/main/assets/readme/brand-header.png" alt="Jannik Reinhard — I help enterprises ship secure AI agents" width="100%">
  </a>
</p>
<p align="center">
  <a href="https://jannikreinhard.com/">Website</a> ·
  <a href="https://www.linkedin.com/in/jannik-r/">LinkedIn</a> ·
  <a href="https://x.com/jannik_reinhard">X</a> ·
  <a href="https://www.youtube.com/@jannikreinhard">YouTube</a>
</p>
<!-- jr-brand:end -->

# Intune Company Portal tray

**Type:** Tool or application · **Status:** Community project

## Overview

System tray tool that extends Intune Company Portal with quick-access device management actions.

This Windows system tray tool gives users quick access to common Microsoft Intune and support actions without opening several portals or applications.

![Company Portal system tray overview](assets/tooloverview.png)

## Quickstart

This repository contains the V2 tray client. For the older script discussed in [intune-scripts #20](https://github.com/JayRHa/intune-scripts/issues/20), check the installed startup entry before migrating so both versions do not run at once.

Run `./tests/SystemInfo.Tests.ps1` for the offline adapter and update checks. For an interactive pilot on Windows, sign in as the intended user, start the [tray client](sources/IntuneSystemTrayV2/IntuneSystemTrayV2/Create-IntuneSystemtrayV2.ps1) from its folder and inspect the icon and device information. Avoid triggering a sync during this check. After installing to a pilot device, restart, sign in again and verify a single icon and a working menu. A background SYSTEM session cannot confirm the user experience.

Get the source locally:

```bash
git clone https://github.com/JayRHa/intune-company-portal-tray.git
cd intune-company-portal-tray
```

## Features

| Action | What It Does |
| --- | --- |
| Sync Device | Starts a device sync with Microsoft Intune |
| Company Portal | Opens the Company Portal |
| Quick Assist | Starts Microsoft's remote support tool |
| Troubleshoot | Opens the included troubleshooting workflow |
| System Info | Shows useful device information |
| Change Password | Opens the password change experience |

## Deployment

The repository includes a ready-to-upload `install.intunewin` package. You can also review or adapt the installation source in `sources/`.

Test the package with a limited Microsoft Intune assignment before deploying it to all users.

## License

This project is available under the terms in [LICENSE](LICENSE).

<!-- jr-brand-footer:start -->
---

[Articles and guides](https://jannikreinhard.com/) · [Repository index](https://github.com/JayRHa/.github/blob/main/REPOSITORIES.md)
<!-- jr-brand-footer:end -->
