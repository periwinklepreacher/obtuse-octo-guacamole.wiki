## <span style="background-color:yellow; ">rtorrent Upstart OpenVPN Debian Linux AMD64 (Mint 17.2)</span>

Follow this link to get `rtorrent` installed and running on a debian system:
[How to Install and Configure: `ruTorrent`, `rtorrent`, `Libtorrent`, `XMLRPC`, `Screen` (Debian 7 Wheezy) ](http://terminal28.com/how-to-install-and-configure-rutorrent-rtorrent-libtorrent-xmlrpc-screen-debian-7-wheezy/)

> NOTES:

> Skip the `init.d` integration as the scripts that follow use `upstart` and `openvpn` to secure and monitor an `rtorrent` daemon.

> `dtach` instead of `screen` is used to disconnect the controlling terminal. `screen` may work fine but has not been tested. `upstart` is unusable and annoyingly unstable when process forks are misconfigured. BEWARE!

> Install XMLRPC. `--disable-cplusplus` was not required for `sudo ./configure`.

**rtorrent upstart (these files should be copied to /etc/init)**

Upstart is an event-based replacement for the /sbin/init daemon which handles starting of tasks and services during boot, stopping them during shutdown and supervising them while the system is running.

It was originally developed for the Ubuntu distribution, but is intended to be suitable for deployment in all Linux distributions as a replacement for the venerable System-V init.

These `upstart` service definitions are invoked when `upstart` `torrent-up` and `torrent-down` events are emitted by the bash scripts referenced in `torrent.openvpn.conf`. Extensive pre-checking is done to verify that all configuration requirements are satisfied and that errors are logged. Look in `/var/log/messages` for any detected `torrent` or `port-forward` configuration problems.

| file | description |
|------|-------------|
| **rtorrent.conf** | Start and stop `rtorrent` as an upstart controlled service. `rtorrent` is started when the VPN is established and terminated when the VPN is disconnected.|
| **port-forward.conf** | Polls PIA server for port forward assignment. Polling is started when VPN is established and terminated when VPN is disconnected. |

**OpenVPN Scripts and Configuration (these files should be copied to /etc/openvpn)**

In the context of an OpenVPN connection, split routing refers to the practice of routing only some traffic over the VPN, while letting other traffic directly access the Internet. What is routed over the VPN will be `rtorrent` traffic, while web surfing, email, etc. will go directly to the Internet. The `rtorrent` deamon is bound to the VPN tunnel, while using the default gateway of the physical address for everything else.

Traffic is routed through the VPN by creating a routing table specific to the `rtorrent` application as done by `rtorrent-up.sh`, instructing OpenVPN server not to push routing information by using the `route-nopull` flag as configured by `torrent.openvpn.conf`, then by having `rtorrent` bind to the local IP address of the VPN tunnel using the `rtorrent` command line option `-b <IP Address>` as defined in `rtorrent.conf`. This mechanism relies on the `rtorrent` application to be well behaved and to not leak directly to the internet even during failure scenarios.

| file | description |
|------|-------------|
|**rtorrent-up.sh** | Creates a split routing table to restrict `rtorrent` traffic to the VPN. Also emits an upstart torrent-up event to launch `rtorrent` as a service bound to the local VPN interface. |
| **rtorrent-down.sh** | Deletes the torrent split routing table and emits an upstart torrent-down event. The event will cause `rtorrent` to be shut down and to clean up any temporary files. |
| **torrent.openvpn.conf** | Sample OpenVPN configuration file. Pay attention to the following attributes: script-security, route-nopull, up, down, and auth-user-pass. |
| **login.ini** | Two line file. First line is VPN username, and second line is VPN password. |
| **pia-clientid.ini** | Unique string composed of letters and numbers. Can be generated using the following commands: <code>head -n 100 /dev/urandom &#124; md5sum &#124; tr -d " -"</code> |

By default Mint uses `ufw` as a front-end for manipulating the `netfilter` firewall. Uncomplicated Firewall is particularly well-suited for host-based firewalls. The following example defines a rule to unambiguously restrict `rtorrent` to the local network and VPN by filtering the output chain based on the `rtorrent` user. See `setuid` definition in the `rtorrent.conf` upstart script.

Unfortunately the following was implemented by replacing `ufw` with `iptables` suite of management tools. Mint network management appears to integrate tightly to `ufw` so the following example is probably not the best implementation.

Add the following to `/etc/init.d/iptables-persistent`

```
OWNER=rakshasa
LOCALNET=192.168.1.0/24
log_action_cont_msg "Restricting access to eth0 by ${OWNER} "
/sbin/iptables-save | /bin/grep -v RAKSHASA | /sbin/iptables-restore
/sbin/iptables -I OUTPUT -o eth0 ! -d ${LOCALNET} \
               -m owner --uid-owner ${OWNER} \
               -j DROP -m comment --comment RAKSHASA
```
It may be a case of over-engineering but this `iptables` rule prevents `rtorrent` from leaking directly to the internet even if `rtorrent` should happen to have a program bug that causes it to ignore the `-b <IP Address>` command-line directive.

**rtorrent XMLRPC (the following file should be renamed to rtrpc, made executable, and copied to /usr/bin)**

| file | description |
|------|-------------|
| **rtrpc.py** | Python module for interacting with `rtorrent`'s XML-RPC interface. The port-forward.conf script assumes this script is executable and available in /usr/bin or in a PATH location supported by upstart. |

