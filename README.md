# Setting Up Pi-Hole on Your Router

This guide explains how to configure your router to use Pi-Hole as your DNS server, enabling network-wide ad blocking across all connected devices.

## Prerequisites

Before configuring your router, ensure:

- Pi-Hole is installed and running on a device on your network
- You know the IP address of your Pi-Hole instance (e.g., `192.168.1.10`)
- Devices on your network are connected to the router

## TP-Link Routers

### Standard TP-Link Wireless Routers (e.g., Archer Series)

1. Log in to your TP-Link router's web UI
2. Navigate to **Advanced** > **Network** > **DHCP Server**
3. Enter your Pi-Hole IP address in the **Primary DNS** field
4. Click **Save** to save the changes
5. Click **Reboot** to restart the router
6. Your devices will reconnect and start using the Pi-Hole DNS

### TP-Link Deco Mesh Systems

**Before starting:**
- Have the latest Deco app installed
- Connect your mobile phone to the Deco Wi-Fi network
- Use the owner's account
- Force-close the Deco app and relaunch it

**Setup Steps:**
1. Open the Deco app and log in with your TP-Link account
2. Navigate to **More** > **Advanced** > **DHCP Server**
3. Enter your Pi-Hole IP address in the **Primary DNS** field
4. Click **Save**
5. Reboot the main Deco unit
6. The Pi-Hole DNS will take effect across the Deco network

## ASUS Routers

### Determine Your Firmware Version

Check your router's firmware version to determine which setup method to use:
- **Firmware >= 3.0.0.4.386.45898**: Use WAN DNS settings
- **Firmware < 3.0.0.4.386.45898**: Use LAN DHCP settings

### Method 1: WAN DNS Settings (Firmware >= 3.0.0.4.386.45898)

1. Connect your PC to the ASUS router via Wi-Fi or Ethernet
2. Open a web browser and enter your router's LAN IP or go to `http://www.asusrouter.com`
3. Log in with your router credentials
4. Go to **WAN** > **Internet Connection** tab
5. Set **Connect to DNS Server automatically** to **No**
6. Enter your Pi-Hole IP address in the DNS server fields
7. Click **Apply** to save the settings

### Method 2: LAN DHCP Settings (Firmware < 3.0.0.4.386.45898)

1. Connect your PC to the ASUS router via Wi-Fi or Ethernet
2. Open a web browser and enter your router's LAN IP or go to `http://www.asusrouter.com`
3. Log in with your router credentials
4. Go to **LAN** > **DHCP Server** tab
5. Enable **Enable Manual Assignment**
6. Select your Pi-Hole device from the **Client name** dropdown
7. Click the **Add/Delete** button
8. Enter your Pi-Hole IP address in the **DNS server** field
9. Click **Apply** to save the settings

### IPv6 Setup (Optional)

If your network uses IPv6:

1. Go to **IPv6** > **IPv6 DNS Setting**
2. Enter your Pi-Hole IPv6 IP address in the IPv6 DNS server field
3. Click **Apply** to save

## Troubleshooting

### Ads Not Blocked
- If devices are connecting via a VPN client, ads cannot be blocked
- Ensure your Pi-Hole instance is running and accessible from your network
- Verify the Pi-Hole IP address is correct

### Devices Not Using Pi-Hole
- Power cycle your router and connected devices
- Check your Pi-Hole admin dashboard for connected clients
- Verify DNS settings were saved correctly in your router

### Network Connection Issues
- If you lose internet connectivity, temporarily revert to default DNS settings
- Ensure your Pi-Hole has a fallback DNS configured (e.g., Cloudflare 1.1.1.1 or Google 8.8.8.8)

## Additional Resources

- [TP-Link Pi-Hole Support](https://www.tp-link.com/us/support/faq/3230/)
- [ASUS Pi-Hole Support](https://www.asus.com/us/support/faq/1046062/)
- [Pi-Hole Official Documentation](https://docs.pi-hole.net/)

## Note on WAN vs LAN DNS Settings

The functional difference between WAN and LAN DNS settings on ASUS routers is minimal for client devices. The main difference appears in the Pi-Hole console logs. Choose the method based on your firmware version for best compatibility.
