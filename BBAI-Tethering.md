# BBAI Tethering
By default BeagleBone AI provides tethering service to browse internet during connection to the board via WiFi. 
It's good idea to change the defaults of your AP for security reasons.

### What's going on
First lets look what services currently available, for that purpose use build in services manager **systemctl**.

`~ systemctl -a`
Show service info: systemctl cat bb-bbai-tether.service {
# /lib/systemd/system/bb-bbai-tether.service
[Unit]
Description=BBAI brcmfmac tether Service
After=local-fs.target

[Service]
ExecStart=/usr/bin/bb-bbai-tether
Type=forking
Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
}
view /usr/bin/bb-bbai-tether {
# Include defaults if available
if [ -f /etc/default/bb-wl18xx ] ; then
	. /etc/default/bb-wl18xx
fi

if [ "x${USE_PERSONAL_SSID}" = "x" ] ; then
	wifi_ssid="BeagleBone"
else
	wifi_ssid="${USE_PERSONAL_SSID}"
fi

if [ "x${USE_PERSONAL_PASSWORD}" = "x" ] ; then
	wifi_password="BeagleBone"
else
	wifi_password="${USE_PERSONAL_PASSWORD}"
fi
}
sudo vim /etc/default/bb-wl18xx
systemctl restart  bb-bbai-tether.service