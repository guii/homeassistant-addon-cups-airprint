# AirPrint / IPPS setup

This fork fixes two things that broke AirPrint on the original addon:

1. **"Unable to communicate with the printer"** on macOS/iOS — caused by the
   IPPS certificate not listing the name the printer is discovered as. The addon
   now generates a certificate with the right SANs automatically.
2. **"Have to restart CUPS to print"** — caused by the printer dropping off USB
   when it enters idle power-save. A keepalive pokes it every 2 min, and a
   self-healing path restarts the addon if a job still gets stuck.

The certificate is **self-signed**, so each device must trust it once. Steps
below.

## 1. Get the certificate

After installing/updating the addon, grab the cert CUPS is serving. On a Mac:

```bash
openssl s_client -connect HOME_ASSISTANT_IP:631 -showcerts </dev/null 2>/dev/null \
  | openssl x509 -outform PEM > ~/Desktop/cups-printer.crt
```

(replace `HOME_ASSISTANT_IP`, e.g. `192.168.1.2`)

Or in a browser, open `https://HOME_ASSISTANT_IP:631/`, click the "not secure"
warning → Certificate → drag the certificate icon to your Desktop.

## 2. Trust it on macOS

1. Double-click `cups-printer.crt` → it opens in **Keychain Access**.
2. Save it into the **login** or **System** keychain.
3. Find "Home Assistant CUPS" (or the CN shown) in the list, double-click it.
4. Expand **Trust** → set *When using this certificate* to **Always Trust**.
5. Close the window and authenticate.

AirPrint should now discover and connect to the printer without the
"Unable to communicate" error.

## 3. Trust it on iOS / iPadOS

1. Get `cups-printer.crt` onto the device (AirDrop from the Mac, email it to
   yourself, or download it from a web page in Safari).
2. **Settings → General → VPN & Device Management →** install the downloaded
   profile.
3. **Settings → General → About → Certificate Trust Settings** → enable
   full trust for the certificate.

## 4. Verify

- Add the printer from macOS **System Settings → Printers & Scanners** via
  AirPrint (it should appear and connect — no error).
- Print a test page. Wait > 5 min, then print again. It should still work
  without restarting the addon (keepalive).

## Tuning (addon options)

| Option | Default | Purpose |
|---|---|---|
| `printer_vidpid` | `04f9:0027` | USB vendor:product of the printer (HL-2030). Change if you use a different printer. |
| `keepalive_interval` | `120` | Seconds between USB keepalive pokes. Lower if the printer still sleeps. |
| `recovery_threshold` | `90` | Seconds a job may stay pending with the printer off-USB before self-restart. |
| `recovery_enabled` | `true` | Turn the self-healing restart off if you don't want it. |

## If the keepalive doesn't prevent sleep

Every printer firmware handles USB idle differently. If `lsusb`-based pokes
don't reset your HL-2030's sleep timer (watch the device number in
`lsusb` — if it keeps climbing, sleep is still happening), lower
`keepalive_interval` to `60`. As a last resort the printer's own sleep timer
can be extended via the Brother driver utility.
