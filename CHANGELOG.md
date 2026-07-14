## v1.9

- **AirPrint/IPPS fix**: generate a TLS certificate with correct Subject
  Alternative Names (container hostname, `homeassistant.local`, all host IPs)
  so macOS/iOS stop rejecting IPPS with "Unable to communicate with the
  printer". Regenerated only when missing or when the hostname changes.
- **USB keepalive**: new service pokes the printer's USB endpoint every
  `keepalive_interval` seconds (default 120) to prevent idle power-save, which
  is what made the HL-2030 drop off USB and forced manual CUPS restarts.
- **Self-healing**: if a job is still pending while the printer is absent from
  USB, the addon restarts itself via the Supervisor API (USB bus reset wakes
  the printer, fresh libusb scan). The spool is now persistent, so the queued
  job survives and prints after recovery.
- New config options: `printer_vidpid`, `keepalive_interval`,
  `recovery_threshold`, `recovery_enabled`.

## v1.7

- Fix the issue with "ulimit" size and permissions
  
## v1.5

- Update Debian Base to 7.6.2
- Add HP drivers (printer-driver-hpcups)
