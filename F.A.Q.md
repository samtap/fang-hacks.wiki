# Frequently Asked Questions

## The device reboots automatically after ~30 seconds
This happens when the watchdog-timer module (snx_wdt) isn't unloaded. Some people have reported this on the old firmware. Since there's no way to downgrade, it's difficult to develop a fix. Upgrading the firmware is much easier and should resolve the issue.

## Telnet and ssh logins ask for a password
The default password is ismart12

## The RTSP server doesn't start
The cloud apps don't cooperate with the RTSP server, you can't use both at the same time. Check the process list on the status page to determine if the cloud apps (iCamera or iSC3S) or RTSP server (snx_rtsp_server) are running.

## Things don't appear to work, rtsp server refuses to start or other weird issues
There's a chance you've hit a bug, but most likely your sd-card is corrupt. Either it is defective, or the filesystem is messed up. Try to login using ssh and manually run a script, i.e. /media/mmcblk0p2/data/etc/scripts/20-rtsp-server. Check for mmcblk0p2 related errors using 'tail /var/log/messages' and 'dmesg'. Not succesfully completing the filesystem resize operation is often the cause of a messed up filesystem.

## The timezone is incorrect
The timezone for uClibc should be specified in POSIX.1 (Olson) format. You can set it using the status page or by changing /etc/TZ directly. For more info and examples see:
- http://www.di-mgt.com.au/wclock/tz-syntax.txt
- http://svn.fonosfera.org/fon-ng/trunk/luci/modules/admin-fon/root/etc/timezones.db 