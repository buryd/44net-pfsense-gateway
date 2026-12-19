# Security

This repository documents a public-facing gateway. Treat every live address, key, and firewall change as production material.

## Do not publish

- WireGuard private keys or pre-shared keys
- 44Net Connect configuration downloads
- pfSense `config.xml` backups
- Proxmox VM backups of the firewall
- Screenshots that show keys, QR codes, or full tunnel configs

Use the placeholders in `examples/` when sharing notes.

## Report a documentation problem

If a procedure in this repository would expose a management interface, leak traffic around the tunnel, or leave inbound ports open by default, open an issue with the document name and the step that is wrong. Do not include live keys or production addresses in the issue.
