# Firewall, SSH and configuration management

This optional chapter explains the boundaries before suggesting changes. The examples are not a substitute for testing on your own network. Keep console access when changing firewall or SSH settings.

## UFW and iptables

UFW is a firewall management frontend. Ubuntu may use an iptables compatibility layer backed by nftables. Rules added directly with `iptables` can interact with UFW in surprising ways, may not persist after reboot, and can make troubleshooting harder. Choose one management approach and understand the complete ruleset before mixing tools.

Inspect without changing rules:

```bash
sudo ufw status verbose
sudo iptables -L -n -v
sudo ip6tables -L -n -v
sudo nft list ruleset
```

Some commands may not be installed or available. Output can include sensitive addresses. UFW status alone is not a complete view of all possible firewall rules.

For a simple UFW setup, follow the SSH safety procedure in the [README](README.md#optional-ufw-firewall). Add web access only if required and after checking whether the machine is on a trusted network:

```bash
sudo ufw allow 80/tcp comment 'HTTP'
sudo ufw allow 443/tcp comment 'HTTPS'
sudo ufw status numbered
```

These examples allow connections from all reachable networks, not just your home LAN. For a portable server, restrict sources or disable exposure when changing networks. Do not expose database administration tools just because Apache is reachable.

Undo only rules you intentionally added. Check the numbered list and delete each matching rule by its current number with `sudo ufw delete NUMBER`. The numbers change after deletion. `sudo ufw disable` disables UFW filtering but keeps its rules. It does not necessarily remove rules managed by other tools. Avoid `ufw reset` unless you intend to delete UFW rules and have a recovery plan.

## SSH changes

Before disabling password authentication or changing the port:

1. Confirm physical console access.
2. Install and test a public key in a second session.
3. Back up the configuration file you will actually change.
4. Check the effective configuration, including drop in files and Match blocks.
5. If changing the port, allow the new port in the firewall first.
6. Validate with `sudo sshd -t`, reload the service and test a new session before closing the old one.

Ubuntu may use socket activation or configuration drop ins. Inspect the installed setup before editing. To undo a change, restore the saved file, validate again and reload the appropriate service. Confirm a new login before removing an old firewall rule. A different port is not a replacement for authentication.

## Environment files

See [environment files](cap-2.md#environment-files) for `.env` basics and [Python environments with uv](cap-2.md#python-environments-with-uv) for project environments. They are separate concepts. Never commit credentials or put secret files inside a public web root. A `.gitignore` rule does not remove already tracked secrets.

## Kernel settings

The repository's [historical sysctl file](etc/sysctl.conf) was written for a different setup. Do not apply it wholesale. Reverse path filtering, IPv6 router advertisements, ICMP and TCP options can affect VPNs, diagnostics and mobile networking. Inspect current defaults first, document each reason and test the rollback.

Systemd supports glob patterns in `sysctl.d`, but behavior depends on how the configuration is applied. Network managers can also control interface settings. Record both the old runtime value and the configuration source before changing anything.

## Backups and recovery

Before configuration changes, save the original file with restricted permissions, note what was changed, and know how to restore it. Test backups by restoring to a safe location. For PostgreSQL and Forgejo, use a consistent, documented backup method rather than copying live database files at random.
