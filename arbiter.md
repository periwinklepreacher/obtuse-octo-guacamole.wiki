## <span style="background-color:yellow; "></span>

Simple script that limits uTorrent bandwidth by enabling the uTorrent scheduler whenever SABnzbd is in a 'Downloading' state. The underlying communications framework could be used to implement a different set of cross-application schedules and priorities.

    usage: arbiter [-h]
        --shost SHOST --sport SPORT --apikey APIKEY
        --uhost UHOST --uport UPORT --uname UNAME --upasswd UPASSWD
        [--level {info,all,warning,critical,error,debug}]
        [--logfile LOGFILE]

    optional arguments:
      -h, --help            show this help message and exit
      --shost SHOST         IP or name of SABnzbd host.
      --sport SPORT         SABnzbd API port.
      --apikey APIKEY       This key gives 3rd party programs full access to
                            SABnzbd API.
      --uhost UHOST         IP or name of uTorrent host.
      --uport UPORT         uTorrent WebUI port.
      --uname UNAME         uTorrent WebUI user name.
      --upasswd UPASSWD     uTorrent WebUI password.
      --level {info,all,warning,critical,error,debug}
                            Console messages are filtered by this severity.
      --logfile LOGFILE     Name of the log file. The log file is not filtered
                            by the level setting.

**Installation**

Copy the arbiter script into a location accessible by cron. For example, as root user copy the script to `/root/arbiter`. Set execute permissions and ownership of the script using `chmod 755 arbiter` and `chown root:root arbiter`.

Run manually to verify installation and file permissions then add to cron.
```
/root/arbiter \
    --shost sabnzbdhost --sport 8100 --apikey 9d35c65529e0229f1ae3f \
    --uhost utorrenthost --uport 8200 --uname homer --upasswd doh
```
 Running the script every 5 to 15 mins should be fine.
```
crontab -e
*/5 * * * * /root/arbiter \
        --shost sabnzbdhost --sport 8100 --apikey 9d35c65529e0229f1ae3f \
        --uhost uthost --uport 8200 --uname homer --upasswd doh \
        >/dev/null 2>&1
```

**Verification**

| Step 1 | Verify that Python 2.7.X is installed |
|------:|:------|
| Command | `python2 --version` |
| Output | `Python 2.7.10` |

| Step 2 | Verify that execute permissions are set properly |
|------:|:------|
| Command | `ls -la arbiter` |
| Output | `-rwxr-xr-x 1 root root 8221 Jan 04 19:02 arbiter` |

| Step 3 | Verify that SABnzbd Host, Port, Key are configured and enabled|
|------:|:------|
| Command | SABnzbd > Config > General |
![SABnzbd API Configuration](https://cloud.githubusercontent.com/assets/13878068/10260907/b18fc42e-694e-11e5-9ed0-e919ac78b959.jpg)

| Step 4 | Verify that uTorrent Host, Port, User, Password are configured and enabled|
|------:|:------|
| Command | uTorrent > Preferences > WebUI |
![uTorrent WebUI Configuration](https://cloud.githubusercontent.com/assets/13878068/10261052/dc13b142-6953-11e5-98d9-d85308969b0c.jpg)

| Step 5 | Verify that running `arbiter` manually in a bash shell generates a log entry (default location is `/var/log/arbiter.log`) |
|------:|:------|
| Command | `tail -f /var/log/arbiter.log` |
| Output | `Jan-16 04:00:01 INFO SABnzbd is IDLE uTorrent sched_enable set to 0` |
|| `Jan-16 13:50:01 INFO SABnzbd is Downloading uTorrent sched_enable set to 1` |