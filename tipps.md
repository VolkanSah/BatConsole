### Optional: Stop waiting for the network at boot

Useful if the system waits a long time for a network connection, for example when using WiFi.

```
sudo systemctl mask systemd-networkd-wait-online.service
```
#### Reboot to test the change.

⚠️ Networking still works, but services that need a connection immediately at boot may start before it is ready.

To undo:

```
sudo systemctl unmask systemd-networkd-wait-online.service
```
