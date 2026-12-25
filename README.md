# Ping Monitor

**Copyright © 2026 Shawn DuRee. All rights reserved.** Proprietary software. This repository holds only the official downloads and documentation. The source code is not public. Use is governed by [LICENSE.txt](LICENSE.txt).

Ping Monitor checks printers, servers, routers, websites and other devices on a schedule (ping, TCP port or web check) and alerts you when one goes down: desktop notifications, email, Microsoft Teams, text messages (SMS), reminders and a weekly uptime report. It includes groups, dependencies, quiet hours, maintenance windows, network scanning, CSV import an optional background service and a notification-area icon to control it. On Windows, everyone who signs in to the computer shares the same devices, settings and log. It runs on Windows and Ubuntu/Debian Linux.

## Screenshots

![Device dashboard with uptime, response times and a device down](screenshots/pm-main.png)
*Devices grouped your way, with live status, uptime and response times. Outages raise a banner, a desktop alert, email and Teams.*

![Device details with 24h/7d/30d/90d uptime and response-time chart](screenshots/pm-details.png)
*Per-device uptime history, response-time chart and outage log, exportable to CSV.*

<sub>Screenshots show fictional sample devices and simulated history in the 14-day trial.</sub>

## Download

Get the latest version from **[Releases](../../releases)**:

| File | What it is |
|---|---|
| `PingMonitor-<version>-x64.msi` | Windows installer (includes everything it needs). |
| `ping-monitor_<version>_all.deb` | Ubuntu/Debian package. Install with `sudo apt install ./ping-monitor_<version>_all.deb` (uses the system's Python 3.10+ and python3-tk). |
| `*.sha256` | SHA-256 checksums for verifying downloads. |

Check a download: `Get-FileHash .\PingMonitor-<version>-x64.msi -Algorithm SHA256` on Windows, or `sha256sum ping-monitor_<version>_all.deb` on Linux, and compare with the `.sha256` file.

From version 2.2.0, Ping Monitor checks this page once a day. The Windows version can download and install the update for you; on Linux it links to the download. You can turn the check off in **Settings ▸ Updates**. To upgrade from 2.1.0 or earlier, download the newer installer from Releases and run it: it replaces the old version and keeps your devices, settings, history and license. The Windows installer is not yet code-signed, so SmartScreen may warn. Choose **More info ▸ Run anyway** only if the checksum matches.

## Buy a license

Every download includes a full **14-day free trial**, with no sign-up. After the trial, monitoring pauses until a license key is entered (your devices, settings and history are kept) needs a license key.

1. **Order:** online checkout is being set up. Until it's live, [open a "License request" issue](../../issues/new?title=License%20request) saying who the license is for (a company or organization name is fine) and how many computers it will run on. **Don't post payment details or private information there:** you'll be sent a secure payment link.
2. **Receive your key:** after payment, your license key is emailed to you, normally within one business day.
3. **Activate:** in Ping Monitor click **Enter license key** in the bar at the top (or **ⓘ About ▸ License key…**), paste the key (or load the `.lic` file) and click **Activate**.

Each key is issued to one named customer and is used under the terms of [LICENSE.txt](LICENSE.txt).

## ⚠️ Important warnings

- **Do not rely on Ping Monitor as your only safeguard for critical systems.** Alerts can be delayed or missed, for example when the computer running it is off, asleep or offline, when email, Teams or text-message delivery fails, during quiet hours or maintenance windows, or when a check itself is blocked by a firewall.
- **Only monitor or scan devices, networks and services that you own or are authorized to monitor.** Network scanning without permission may be illegal or breach your provider's terms.
- Frequent checks create network traffic and may trigger security alerts or rate limits on the monitored systems. Use sensible intervals.
- The email password, Teams webhook and text-message API keys you enter are saved in your settings. On Windows they are encrypted for the computer, and everyone who can sign in to it can use Ping Monitor and change its settings; on Linux they are only encoded and protected by the settings file being readable just by you. Use a dedicated mailbox or app password for alerts, and protect the computer and accounts that run Ping Monitor.

## Disclaimer and limitation of liability

THE SOFTWARE IS PROVIDED **"AS IS" AND "AS AVAILABLE", WITHOUT WARRANTY OF ANY KIND**, EXPRESS OR IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY, FITNESS FOR A PARTICULAR PURPOSE, ACCURACY AND NON-INFRINGEMENT.

TO THE MAXIMUM EXTENT PERMITTED BY LAW, **IN NO EVENT SHALL THE AUTHOR OR COPYRIGHT HOLDER BE LIABLE** FOR ANY CLAIM, DAMAGES OR OTHER LIABILITY, INCLUDING ANY DIRECT, INDIRECT, INCIDENTAL, SPECIAL, CONSEQUENTIAL OR EXEMPLARY DAMAGES (SUCH AS DOWNTIME, MISSED OR LATE ALERTS, LOSS OF DATA, BUSINESS OR PROFITS), HOWEVER CAUSED AND UNDER ANY THEORY OF LIABILITY, ARISING FROM OR IN CONNECTION WITH THE SOFTWARE OR ITS USE, EVEN IF ADVISED OF THE POSSIBILITY OF SUCH DAMAGE.

You use the software at your own risk. Some jurisdictions do not allow certain exclusions, so some of the above may not apply to you. If this summary and [LICENSE.txt](LICENSE.txt) differ, LICENSE.txt governs.

## Third-party software

The Windows installer includes the Python runtime with Tcl/Tk and its other bundled libraries, each under its own open-source license (see THIRD-PARTY-NOTICES.txt, installed with the program). On Linux, the system's own Python and Tk are used.
