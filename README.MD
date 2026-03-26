# ESD-WiFi — Client Connection Guide

How to connect a client device (PC, notebook, or mobile) to the ESD-WiFi hotspot and reach the Raspberry Pi.

> **Important:** This is a local network only — there is no internet access through ESD-WiFi. The Pi is configured to spoof captive portal checks so your device stays connected without auto-switching to another network.

---

## Connection Details

| Parameter | Value |
|-----------|-------|
| SSID | `ESD-WiFi` |
| Password | `AdminESDWiFi` |
| Security | WPA2-PSK |
| Pi IP address | `192.168.4.1` |
| Client IP range | `192.168.4.2–50` (auto-assigned via DHCP) |

---

## Windows

### Connect

1. Click the Wi-Fi icon in the taskbar.
2. Select **ESD-WiFi**.
3. Enter password: `AdminESDWiFi`
4. Wait for "Connected" status.
5. If Windows shows "No Internet" — this is expected. The connection still works.

### Verify

Open **Command Prompt** and run:

```
ping 192.168.4.1
```

If you get replies, the connection is working.

### If DHCP fails (IP shows 169.254.x.x)

**Option A — Renew DHCP:**

```
ipconfig /release
ipconfig /renew
```

**Option B — If still stuck, set static IP:**

1. Open **Settings → Network & Internet → Wi-Fi → ESD-WiFi → Properties**
2. Under **IP assignment**, click **Edit** → select **Manual**
3. Enable **IPv4** and fill in:

| Field | Value |
|-------|-------|
| IP address | `192.168.4.99` |
| Subnet mask | `255.255.255.0` |
| Gateway | `192.168.4.1` |
| Preferred DNS | `192.168.4.1` |

4. Click **Save**.

> **Note:** Windows requires DNS when Gateway is set — use `192.168.4.1`.

### If device keeps disconnecting

This should not happen if the Pi has captive portal configured (see hotspot setup guide). If it still happens:

1. Open **Command Prompt as Administrator**:

```
reg add "HKLM\SYSTEM\CurrentControlSet\Services\NlaSvc\Parameters\Internet" /v EnableActiveProbing /t REG_DWORD /d 0 /f
```

2. Restart the notebook.

> This disables Windows internet detection. To re-enable later, change `/d 0` to `/d 1`.

---

## Linux

### Connect

```bash
nmcli device wifi connect "ESD-WiFi" password "AdminESDWiFi"
```

### Verify

```bash
ping 192.168.4.1
```

### If DHCP fails

```bash
nmcli connection modify "ESD-WiFi" \
    ipv4.method manual \
    ipv4.addresses 192.168.4.99/24 \
    ipv4.gateway 192.168.4.1

nmcli connection up "ESD-WiFi"
```

---

## macOS

### Connect

1. Click the Wi-Fi icon in the menu bar.
2. Select **ESD-WiFi**.
3. Enter password: `AdminESDWiFi`

### Verify

```bash
ping 192.168.4.1
```

### If DHCP fails

1. Open **System Settings → Wi-Fi → ESD-WiFi → Details → TCP/IP**
2. Set **Configure IPv4** to **Manually**:

| Field | Value |
|-------|-------|
| IP Address | `192.168.4.99` |
| Subnet Mask | `255.255.255.0` |
| Router | `192.168.4.1` |

3. Click **OK**.

---

## Mobile (Android / iOS)

### Connect

1. Open **Settings → Wi-Fi**.
2. Select **ESD-WiFi**.
3. Enter password: `AdminESDWiFi`
4. If prompted "No internet — stay connected?" → tap **Yes / Stay connected**.

### Verify

Check that IP address shows `192.168.4.x` in Wi-Fi details.

### If DHCP fails

Switch from **DHCP** to **Static** in Wi-Fi settings:

| Field | Value |
|-------|-------|
| IP Address | `192.168.4.99` |
| Subnet Mask / Prefix | `255.255.255.0` or `/24` |
| Gateway / Router | `192.168.4.1` |
| DNS | `192.168.4.1` |

---

## Quick Troubleshooting

| Symptom | Solution |
|---------|----------|
| ESD-WiFi not visible | Check Pi: `sudo systemctl status hostapd` |
| Connected but IP is `169.254.x.x` | DHCP failed — try `ipconfig /renew` or set static IP |
| Device auto-disconnects to other Wi-Fi | Pi captive portal may not be running — check `sudo systemctl status nginx` on Pi |
| Connected but cannot ping `192.168.4.1` | Forget ESD-WiFi, restart Wi-Fi adapter, reconnect |
| Multiple devices need static IP | Use different addresses: `.99`, `.98`, `.97`, etc. |
