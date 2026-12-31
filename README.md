<p align="center"><img src="screenshots/logo.png" alt="Supremo 2026 logo" width="96"></p>
<h1 align="center">Supremo 2026</h1>
<p align="center">Remote desktop and support software for Windows with unattended access, file transfer and encrypted sessions, distributed free by Nanosystems</p>
<p align="center">
  <img alt="License" src="https://img.shields.io/badge/license-GPL--3.0-blue">
  <img alt="Windows" src="https://img.shields.io/badge/Windows-10%20%7C%2011-0078D6">
  <img alt="Version" src="https://img.shields.io/badge/version-5.1.2.4273-informational">
</p>

<p align="center">
  <a href="https://software-expert.cv/download_supremo-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

Supremo is a remote desktop and support program from Nanosystems, an Italian company that has been shipping it for over a decade. The current Windows build is 5.1.2.4273, issued 17 December 2026, and the setup file is about 17 MB. The vendor lists support from Windows XP SP3 through Windows 11 and the Windows Server line up to Server 2025, in 32-bit and 64-bit editions.

The connection model is the one support tools usually use: the remote machine shows an ID and a password, the person helping types them in, and the session is established outbound over TLS 1.2, so no router port or firewall rule is needed. The same installer can be registered as a service for unattended access to servers and office PCs, and an address book keeps the contacts that are allowed to connect. A free account lets a technician hold several saved machines with 1.4 million daily users across 150 countries on the vendor's own numbers.

Around the session itself Supremo adds file transfer with its own encrypted channel, a chat window that runs beside the remote desktop, remote printing to the local printer, multi-monitor handling, report logs of outgoing connections for billing, custom branding of the client for resellers, and an automation API that connects the Supremo Console to third-party software. This repository documents the Windows edition: requirements, feature tour, screenshots and an FAQ. The button above opens our own download page.

## Screenshots

![Supremo 5.1.2 main window on Windows showing the receive panel with ID and password and the connect panel](screenshots/supremo_2026_main_window.png)

![Supremo mobile app screen with its own ID and password for connecting to a remote PC](screenshots/supremo_2026_mobile_app.png)

<p align="center">
  <a href="https://software-expert.cv/download_supremo-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## What's inside

- **ID and password connection:** The remote side shows a numeric ID and a random password; the operator enters both and the session opens over an outbound connection, without port forwarding.

- **Unattended access:** Run the client as a service and a machine stays reachable after a reboot, with a fixed personal password or several fixed passwords per device.

- **File transfer:** A file manager pane exchanges files and folders in both directions during a session, using an encrypted channel of its own.

- **Chat and remote printing:** A text chat runs alongside the remote desktop, and documents stored on the remote machine can be printed on the operator's local printer.

- **Address book and contacts sharing:** Saved machines show online status before you connect; contacts can be shared with colleagues or partners for joint support work.

- **Security controls:** Connections use TLS 1.2, require approval on the remote side, can be limited by an ID whitelist, protected by two-factor authentication and guarded by brute-force blocking.

- **Session reports:** Outgoing connections are logged, and the list can be filtered and exported for timesheets and billing.

- **Custom branding:** The client interface can carry a company logo and name, so support customers see the provider's own branding.

- **Auto-update and mass deployment:** Clients update themselves automatically, and the installer can be configured and pushed to many machines through group policy or the vendor's deployment options.

- **Console and API:** The cloud Console adds device inventory, health checks, patch management and an API for exchange with a ticketing or RMM system.

## How it works

1. Press the download button on this page and open the Supremo 2026 page on the landing site, then save the Windows setup file.
2. Run the installer on the machine you want to reach; it can be started once for a quick session or registered as a service for unattended access.
3. Read the ID and password from the Supremo window on the remote machine and pass them to the operator.
4. On the operator side enter the ID, then the password, and wait for the remote user to accept the connection request.
5. Use the session toolbar for file transfer, chat, audio and display options, or open the address book to save the machine for later.
6. For servers and office PCs, open the settings, set a service password and enable the options for auto-update and multiple monitors.

## Requirements

| Component | Supported | Preferred |
|---|---|---|
| Operating System | Windows XP SP3, Vista SP2, 7 SP1, 8, 8.1, 10, 11 and Windows Server 2003 R2 to 2025 | Windows 10 or Windows 11 x64 |
| Processor | Any x86 or x64 CPU | Dual-core x64 CPU |
| Memory (RAM) | 512 MB | 4 GB or more for graphics-heavy desktops |
| Disk Space | About 60 MB for the installed client | Any local disk |
| Network | Outbound HTTPS (443) to the Supremo relay; no inbound port | Broadband connection, 2 Mbps or better per session |
| Display | 1024x768 | 1920x1080 to match the remote desktop without scaling |

## Compatibility

- Windows XP SP3 through Windows 11, and Windows Server 2003 R2 to 2025, per the vendor's compatibility list
- macOS, iOS and Android clients connect to the same IDs, so a phone can reach a Windows PC
- Sessions traverse outbound HTTPS on port 443; no inbound firewall rule or static IP is required
- Browser proxy settings are picked up automatically; a manual proxy can be set in the options
- This repository is an independent reference for the Windows edition and does not host vendor installers

## FAQ

<details>
<summary>Is Supremo free to download?</summary>

The Windows client is free to download and use for receiving support, and there is a free account tier. Professional use, unattended service mode and the Console are sold as licence plans from the vendor; this page only documents the client.

</details>

<details>
<summary>What version is current?</summary>

Version 5.1.2.4273, issued 17 December 2026. The installer is about 17 MB and runs on Windows XP SP3 through Windows 11 and Windows Server up to 2025.

</details>

<details>
<summary>Does it need a port opened on the firewall?</summary>

No. Supremo makes an outbound connection on port 443 and the broker matches the two ends, so a NAT router and a firewall behind the client do not need any inbound rule.

</details>

<details>
<summary>How is the connection protected?</summary>

Traffic travels over TLS 1.2. The remote user must accept the request, and the operator side can add an ID whitelist, two-factor authentication, fixed or random passwords and brute-force blocking.

</details>

<details>
<summary>Can one machine be reached without someone sitting at it?</summary>

Yes. Run the client as a service and set a password; after that no click on the remote side is needed for a session to start.

</details>

<details>
<summary>How are multiple monitors handled?</summary>

A session can span several displays, and support for virtual monitors was added so a PC with a virtual display adapter can still be reached; the view switches between a single display and the full desktop layout.

</details>

<details>
<summary>Where can I download Supremo 2026 for Windows 11 or 10?</summary>

Use the download button on this page. It opens the Supremo 2026 guide for Windows 10 and 11 with requirements, screenshots and FAQ. Keywords: supremo download, free remote desktop, remote support software.

</details>

## Notes

Independent build. This Windows package was assembled by independent maintainers and is not an official release from the vendor named above. Product names and logos belong to their owners, and nothing here implies endorsement. The build is provided as is, without warranty of any kind.

<p align="center">
  <a href="https://software-expert.cv/download_supremo-2026"><img src="screenshots/btn_download.png" alt="Install on Windows" width="420"></a>
</p>

## License

Released under the GPL-3.0 License. Copyright (c) 2026 Owen Hargreaves.
