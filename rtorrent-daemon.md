## <span style="background-color:yellow; ">rtorrent OpenVPN Debian Linux (Mint 17.2)</span>

Follow this link to get rtorrent installed and running on a debian system (skip the init.d integration as the scripts that follow use upstart and openvpn to secure and control an rtorrent daemon):
http://terminal28.com/how-to-install-and-configure-rutorrent-rtorrent-libtorrent-xmlrpc-screen-debian-7-wheezy/

**rtorrent upstart (these files should be copied to /etc/init)**

| file | description |
|------|-------------|
| **rtorrent.conf** | Start and stop rtorrent as an upstart controlled service. rtorrent is started when the VPN is established and terminated when the VPN is disconnected.|
| **port-forward.conf** | Polls PIA server for port forward assignment. Polling is started when VPN is established and terminated when VPN is disconnected. |

**OpenVPN Scripts and Configuration (these files should be copied to /etc/openvpn)**

| file | description |
|------|-------------|
|**rtorrent-up.sh** | Creates a split routing table to restrict rtorrent traffic to the VPN. Also emits an upstart torrent-up event to launch rtorrent as a service bound to the local VPN interface. |
| **rtorrent-down.sh** | Deletes the torrent split routing table and emits an upstart torrent-down event. The event will cause rtorrent to be shut down and to clean up any temporary files. |
| **torrent.openvpn.conf** | Sample OpenVPN configuration file. Pay attention to the following attributes: script-security, route-nopull, up, down, and auth-user-pass. |
| **login.ini** | Two line file. First line is VPN username, and second line is VPN password. |
| **pia-clientid.ini** | Unique string composed of letters and numbers. Can be generated using the following commands: <code>head -n 100 /dev/urandom &#124; md5sum &#124; tr -d " -"</code> |

**rtorrent XMLRPC (the following file should be renamed to rtrpc, made executable, and copied to /usr/bin)**

| file | description |
|------|-------------|
| **rtrpc.py** | Python module for interacting with rtorrent's XML-RPC interface. The port-forward.conf script assumes this script is executable and available in /usr/bin or in a PATH location supported by upstart. |

