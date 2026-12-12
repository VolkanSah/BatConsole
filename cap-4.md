# Security audit checklist

This chapter is optional. An audit helps identify questions; it does not prove a system is secure or anonymous. Use it only on systems you own or are authorised to assess. Review output for private information before sharing it.

## Updates and service health

```bash
apt list --upgradable
systemctl --failed
sudo aa-status
```

Check update policies and investigate failed services. Do not disable AppArmor to make this checklist look clean.

## Network exposure

```bash
ip -br address
ip route
sudo ss -tulpn
sudo ufw status verbose
```

For each listening service ask: who needs it, which address is it bound to, and is access controlled? Check IPv4 and IPv6. A firewall can be inactive because another firewall is used; inspect actual configuration rather than assigning a score.

## Accounts and SSH

```bash
getent group sudo
sudo visudo -c
sudo sshd -t
sudo sshd -T | grep -E '^(port|permitrootlogin|passwordauthentication|pubkeyauthentication) '
```

`sshd -T` shows effective configuration for a default context; Match blocks can change settings for specific connections. Keep an existing session and console access when changing SSH. A key based login is useful only if a second login is tested before disabling passwords.

## Backups

Confirm that backups contain the intended repositories, database dumps, configuration and required attachments. Test a restore in an isolated location. Encrypt backup media when necessary, and keep at least one copy separate from the laptop. A Git mirror alone does not capture all Forgejo data or uncommitted work.

## Optional Tor review

If you choose to run Tor, verify its configuration and threat model separately. A grep of configuration files or a routing table cannot prove absence of DNS or WebRTC leaks. Do not expose a database as a hidden service without a specific design and independent security review.

These checks are read only and need no rollback. If an investigation leads to a change, record the original state and a recovery path before applying it.
