# NetJutsu

A native macOS debugging proxy for inspecting and mocking HTTP/HTTPS traffic — a free alternative to Charles and Proxyman, focused on the things mobile developers actually reach for: clean HTTPS inspection, unlimited Map Local mocking, and guided setup across Mac, iOS, and Android.

---

## What it does

- **TLS interception (MITM).** Opt‑in per host — traffic is blind‑tunneled by default, and you enable SSL proxying only for the hosts you want to decrypt. Right‑click a request → *Enable SSL Proxying*. *SSL Endpoints* lists every decrypted host so you can remove them again.
- **Full HTTP inspection.** Request/response headers and bodies, decoded from gzip, deflate and brotli, with JSON and XML pretty‑printing and syntax highlighting. Requests with a query string get a Query tab, and form bodies show as key/value tables. Press ⌘F in any body to search it.
- **See where every request comes from.** A Source column and a one‑click scope bar separate Mac apps, each iOS Simulator, the Android emulator, and devices on your network. Narrow the list to one device, or one app on it.
- **Filters.** Stack any number of filters on URL, method, status code or source, and match all of them or any of them.
- **Map Local (unlimited).** Return a canned response for any matching request — status, headers and body — without the real server ever being contacted. Wildcards are supported, rules persist across launches, and each rule opens in its own resizable editor. Make one straight from a captured response: right‑click → *Map Local from this response…*. Great for forcing edge cases (empty feeds, error codes, specific ad markup).
- **Import from Proxyman.** Bring your existing Map Local rules over from Proxyman's `.config` exports (*Map Local ▸ Import ▸ From Proxyman*).
- **Edit & Resend.** Change the method, URL, headers or body of any captured request and send it again. The resend goes through NetJutsu, so it shows up as a new row.
- **Copy as cURL.** Copy any request as a `curl` command, optionally routed through NetJutsu.
- **Scripts.** Add your own tab to the detail pane with a few lines of JavaScript — handy for pulling the readable fields out of a noisy request or response. Scripts only produce a view; they never change traffic.
- **Automatic Mac system proxy.** NetJutsu points your Mac at itself on launch and cleans up on quit.
- **Automatic updates.** NetJutsu checks for new versions itself (*NetJutsu ▸ Check for Updates…*).

NetJutsu is built for inspecting traffic **you control** — your app's API calls, your test endpoints. Like every HTTP debugging proxy, it can't see QUIC/HTTP‑3 traffic or hosts that use certificate pinning (e.g. inspecting Instagram, Reels, or other hardened third‑party apps won't work — that's a property of those apps, not a NetJutsu limitation).

---

## Requirements

- macOS 26 or later
- For mobile: Xcode (Simulator), or an Android SDK / emulator (`adb` on your `PATH` or in the standard SDK location)

NetJutsu runs with the App Sandbox **off**, because it configures your system network settings (`networksetup`). This is the same reason Charles and Proxyman aren't on the Mac App Store, and it's why NetJutsu is distributed directly here on GitHub rather than through the store.

---

## Install

1. Download the latest `NetJutsu.zip` from [Releases](../../releases).
2. Unzip and drag **NetJutsu.app** to your Applications folder.
3. Open it. Release builds are signed and notarized, so it launches without a Gatekeeper warning.

On first launch NetJutsu generates its own root certificate authority (CA), stored on disk with the private key in your Keychain. Nothing is decrypted until you trust that CA and enable SSL proxying for a host — see below.

---

## Trusting the certificate

Decrypting HTTPS requires the client to trust NetJutsu's CA. Each platform has its own trust store, so you trust it once per device. Everything below is automated or guided from the **Setup** menu in the toolbar.

### Mac

`Setup ▸ Install Certificate on Mac…` → **Install & Trust on This Mac**

macOS asks for your password to change trust settings (that's the OS, not NetJutsu). **Restart your browser afterward** — Chromium caches trust at launch.

> **Note on trust stores:** the macOS keychain covers Safari, Chrome and other Chromium browsers, and the `curl` that ships with macOS (`/usr/bin/curl`). **Firefox** and other `curl` builds (e.g. Homebrew's) use their own trust stores — for those, pass `--cacert <path-to-netjutsu-ca.pem>`. *Reveal Certificate in Finder* in the same sheet shows where it is.

### iOS Simulator

`Setup ▸ Install Certificate on iOS Simulator…` → **Install on All Booted Simulators**

Boot at least one simulator first. A simulator that is erased or newly created needs this again.

### iPhone

`Setup ▸ Install Certificate on iPhone…`

1. Set the iPhone's Wi‑Fi proxy to the Mac address shown in the sheet (Settings ▸ Wi‑Fi ▸ ⓘ ▸ Configure Proxy ▸ Manual).
2. Scan the QR code to open the install page in Safari and download the profile.
3. Install it: Settings ▸ *Profile Downloaded* ▸ Install, then enable it under Settings ▸ General ▸ About ▸ Certificate Trust Settings.

### Android emulator

`Setup ▸ Install Certificate on Android Emulator…`

Android apps ignore user‑installed CAs by default, so rather than rooting the emulator, NetJutsu uses the **network‑security‑config** approach — your *debug* build opts into trusting user certificates. No rooted or writable‑system image required.

1. **Push the certificate and set the proxy** (one click in the sheet). This pushes the CA to the Downloads folder of every booted emulator and points its proxy at `10.0.2.2:9988` (the emulator reaches your Mac at `10.0.2.2`, not the LAN IP).
2. **Install it** in the emulator: Settings ▸ Security & privacy ▸ More security settings ▸ Encryption & credentials ▸ Install a certificate ▸ CA certificate ▸ pick `netjutsu-ca.cer` from Downloads.
3. **Let your debug build trust user certs** — add `res/xml/network_security_config.xml`:

   ```xml
   <?xml version="1.0" encoding="utf-8"?>
   <network-security-config>
       <debug-overrides>
           <trust-anchors>
               <certificates src="system" />
               <certificates src="user" />
           </trust-anchors>
       </debug-overrides>
   </network-security-config>
   ```

   and reference it in `AndroidManifest.xml` on the `<application>` tag:

   ```
   android:networkSecurityConfig="@xml/network_security_config"
   ```

   `<debug-overrides>` applies to debug builds only — your release builds are unaffected.

Android only reads the proxy setting when an app starts, so **relaunch the app you're debugging** after turning the proxy on or off. Don't reboot the emulator for it.

### Android phone

`Setup ▸ Install Certificate on Android Phone…`

For a real device on the same Wi‑Fi as your Mac — no cable or `adb` needed.

1. Point the phone's Wi‑Fi proxy at the Mac address shown in the sheet (Settings ▸ Network & internet ▸ Internet ▸ ⚙︎ next to your network ▸ Advanced ▸ Proxy ▸ Manual; the path varies by manufacturer).
2. Scan the QR code to download `netjutsu-ca.cer`, then install it as a CA certificate (same path as the emulator, step 2).
3. Add the same `network_security_config.xml` to your debug build (emulator, step 3).

When you're done, set the phone's proxy back to **None** — leaving it pointed at a Mac that isn't running NetJutsu breaks the phone's networking until you clear it.

---

## Using it

1. **Trust the CA** and set the proxy for your target (above).
2. Requests appear in the list as they connect. By default HTTPS hosts are blind‑tunneled (you'll see `CONNECT` rows).
3. **Right‑click a request → Enable SSL Proxying** to start decrypting that host. Its requests then show full headers and bodies.
4. **Map Local:** right‑click a response → *Map Local from this response…*, or open *Map Local* and add a rule (or import one). Set the URL pattern, method, status, headers, and body. Saving a rule enables SSL proxying for its host so it can match.

Use **Pause/Resume** to stop proxying without quitting, **No Caching** to strip conditional‑request headers so responses aren't served as `304 Not Modified`, and **Clear** to empty the request list.

---

## Known limitations

- **HTTP/2 is forced to HTTP/1.1** when intercepted; tunneled (uninspected) hosts keep full h2/h3. **HTTP/3 (QUIC) is not inspected.**
- **Certificate‑pinned hosts** can't be intercepted (the client rejects the forged certificate). This is by design on the client's side.

---

## License

NetJutsu is **free to use** but is **not open source**. It is distributed as a
compiled application under a freeware license — see [LICENSE.txt](LICENSE.txt).

In short: you may use it freely, but you may not reverse‑engineer, modify, or
redistribute it, and it is provided **as is, without warranty of any kind**.
