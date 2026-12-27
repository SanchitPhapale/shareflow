# ShareFlow (by SanchitBuilds.com)
Share files and folders between a Windows 11 PC and an Android browser on your own network. No cloud.

## Run on Windows
1. Install Node.js LTS from https://nodejs.org and VS Code from https://code.visualstudio.com.
2. Extract the ZIP. In VS Code: File > Open Folder > `ShareFlow`, then Terminal > New Terminal.
3. `npm.cmd ci` (once, needs internet), then `npm.cmd start`. Or double-click `start.bat`.
4. On the PC open http://localhost:4780. Stop with Ctrl+C.

## Firewall (PowerShell as Administrator, once)
    New-NetFirewallRule -DisplayName "ShareFlow" -Direction Inbound -Protocol TCP -LocalPort 4781 -RemoteAddress LocalSubnet -Action Allow
Remove it with `Remove-NetFirewallRule -DisplayName "ShareFlow"`.

## Connect
- Same Wi-Fi: connect both devices, click "Show QR code", scan with Google Lens, compare the 4-digit code, Approve.
- Hotspot: Settings > Network & internet > Mobile hotspot > On. Join it from Android, then pick the hotspot address (often 192.168.137.1) and show the QR code.

## Use
- Send: "Choose files" or "Choose folder" on either device. Files can be dragged onto the PC.
- Receive: tap a file, or download everything as a ZIP to keep folders. Phone files arrive on the PC in Downloads\ShareFlow.
- Resume: choose the same file again (after reconnecting, within 24 hours).

## Security
The PC screen is reachable only from the PC. QR tokens are single use (2 minutes), sessions end after 60 minutes, one phone at a time.
Traffic is plain HTTP, NOT encrypted: someone on the network could read files or take over the session. Use your own password-protected hotspot for private files.

## Limits
- Phone to PC is SHA-256 verified. PC to phone shows "not verified" until you use "Check a downloaded file".
- PC files are copied temporarily (needs disk space) and removed when the session ends.
- Empty folders are not transferred. Keep the phone screen on while sending.
- ZIP downloads can't resume. Max 50 GB per file.

## Testing
`npm.cmd test` runs automated tests. Not yet tested on real Windows 11 or Android: try a file and a folder in both directions, a large file, Wi-Fi off/on, and hotspot.

## Connecting: one QR code on screen at a time
Click **Show QR code**.
1. **Same Wi-Fi first.** The code opens ShareFlow on the phone. If the phone joins within 30 seconds, approve it on the PC.
2. **Hotspot automatically if not.** After 30 seconds (or when you click "Phone can’t connect?") ShareFlow turns on Windows Mobile Hotspot, using the name and password already set in Windows, and shows a Wi-Fi code. Scan it and tap Connect. When the PC sees the phone on the hotspot, it replaces the code with the ShareFlow code by itself. Scan it and approve.

Android cannot join a Wi-Fi network and open a website from one QR code, so the hotspot route needs two scans, shown one after the other. Nothing is switched on silently: Android asks you to tap Connect.
Needs a Wi-Fi or Ethernet connection to share; some Wi-Fi adapters cannot host a hotspot while joined to Wi-Fi (use Ethernet). If Android says "no internet", stay connected. ShareFlow turns the hotspot off on Ctrl+C only if it turned it on.

## Test locally in VS Code
1. VS Code > File > Open Folder > `ShareFlow`; Terminal > New Terminal (PowerShell).
2. `npm.cmd ci`, then `npm.cmd test`, then `npm.cmd start`.
3. Open http://localhost:4780. Same Wi-Fi: connect both devices to the same router, pick the network, scan, approve.
4. Hotspot: leave the phone off the PC's network, click Show QR code, wait 30 seconds (or click the button), scan the Wi-Fi code, wait for the new code, scan it, approve.
5. Send a file and a folder each way, then Disconnect.

## Cloudflare (free)
Cloudflare cannot run ShareFlow itself: it needs your PC's disk, hotspot and local network. Cloudflare can do two things.
**A. Public landing page (Cloudflare Pages).** Copy `ShareFlow-Complete-Project.zip` into the `site` folder, then in PowerShell in the project folder:
    npx wrangler login
    npx wrangler pages deploy site --project-name shareflow
It prints your `https://shareflow.pages.dev` style address. Dashboard alternative: Workers & Pages > Create > Pages > Upload assets > choose the `site` folder (menu names can change). Add your own domain under the project's Custom domains.
**B. Remote use through a Cloudflare Tunnel (optional, for testing).** A phone on any network, even mobile data, can reach your PC over HTTPS:
1. `winget install --id Cloudflare.cloudflared`
2. Terminal 1: `$env:PUBLIC_HOST=".trycloudflare.com"; npm.cmd start`
3. Terminal 2: `cloudflared tunnel --url http://localhost:4781` and copy the `https://....trycloudflare.com` address it prints.
4. On the PC page paste it into **Tunnel address**, click Show QR code, scan, approve.
Only port 4781 is tunnelled; the PC dashboard stays reachable from the PC only. Files travel through Cloudflare's network. Quick tunnels get a new address each time and are meant for testing; a permanent address needs a free Cloudflare account and a named tunnel with your own domain.
