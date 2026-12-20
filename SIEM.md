# What Went Wrong?

First, I ran into a clipboard issue where the VM wouldn't share the clipboard with my host machine. Even after checking the bidirectional settings, nothing changed. Since it was one of my first times using VirtualBox, I had to do some research. After digging around for a while, I found that the Guest Additions image wasn't loaded—it was set to empty. I noticed this when I tried to update it and `/mnt/cdrom` was empty. The fix was simple: I went to the VM's **Storage** settings and replaced the empty optical drive slot with the Guest Additions `.iso` image.

I also struggled quite a bit setting up the agent on the target machine. I had to manually edit `ossec.conf` because it wasn't pointing to the server IP, and I fought with a command for a while before realizing an extra `~` was breaking the file path. On top of that, I didn't realize at first that I needed separate environments for the server and the target—I had been trying to connect an agent to the same machine acting as the server. To separate them properly, I deployed the Wazuh server in Docker on my main machine and used an Ubuntu VM as the target.

The next day, when I tried to deploy the agents again, the connection to the Docker server failed. `systemctl` reported the agent was running fine, yet it still wouldn't connect. After checking the container connectivity and troubleshooting for a while, I realized I had used the wrong IP address—I was pointing the agent to a VirtualBox host-only virtual adapter IP instead of my host's actual local LAN IP.

---

# Exploring

First, I ran a Hydra SSH brute-force attack against the target:
```bash
hydra -l <user> -P rockyou.txt ssh://<IP-TARGET>
```
The SIEM immediately detected it as a **medium-severity alert (level 8)** and flagged it as a brute-force attack.

<img width="1477" height="755" alt="failed ssh" src="https://github.com/user-attachments/assets/23b4f048-9386-429a-8d36-7f5e8960aa12" />

After that, I ran a TCP connect scan with Nmap:
```bash
nmap -sT <IP-TARGET>/24
```
The SIEM logged this as a **low-severity event (level 4)**. Checking the telemetry statistics also showed a sharp spike in TCP sessions and incoming connections.

<img width="1497" height="715" alt="After nmap scan" src="https://github.com/user-attachments/assets/004e875e-7bc2-4873-9ac2-2130acadf347" />
<img width="1887" height="832" alt="Logs after a scan" src="https://github.com/user-attachments/assets/d4420c92-36aa-499e-8683-e9171f0e8ac9" />

Next, I created a new user on the target machine. The SIEM detected it and grouped it in the Threat Hunting dashboard alongside the SSH attempts, highlighting the overall brute-force activity.

<img width="777" height="447" alt="Multiple failed logins" src="https://github.com/user-attachments/assets/5310f3b7-5bbb-4a83-964c-ea4a381cde64" />

Creating the new user triggered a **medium-severity alert (level 8)**.

<img width="1387" height="847" alt="User added log" src="https://github.com/user-attachments/assets/056639a0-7aea-4e94-8ba5-d08323d83c3e" />

---

# False Positive Triage

While checking File Integrity Monitoring, a false-positive trojan alert appeared in the SIEM. It fired because `rootcheck` (**rule `510`, severity level `7`**) matched strings inside a legitimate binary against a generic regex. Before labeling it a false positive, I needed to verify that the file was actually clean.

<img width="1495" height="851" alt="false positive of trojan" src="https://github.com/user-attachments/assets/7753381b-5dc6-4115-9a67-a175448fdce6" />

1. First, I ran `ls -ld /bin /usr/bin`, which returned `/bin -> usr/bin`. This confirmed `/bin` is simply a symlink to `usr/bin` (standard merged-`/usr` layout).
2. Next, I checked which package owned the binary with `dpkg -S /usr/bin/chfn`, returning `passwd: /usr/bin/chfn`. This confirmed it legitimately belongs to the `passwd` package.
3. Finally, I verified the package's integrity with `dpkg -V passwd`. The empty output confirmed nothing had been modified, proving the alert was a false positive:

```text
vboxuser@Ubuntu:~$ dpkg -V passwd
ls -ld /bin /usr/bin
lrwxrwxrwx 1 root root     7 Apr 20  2026 /bin -> usr/bin
drwxr-xr-x 2 root root 53248 Dec 19 22:15 /usr/bin
```

### Action Taken
Rather than disabling `rootcheck` globally, I created a targeted suppression rule in `/var/ossec/etc/rules/local_rules.xml` using Wazuh's rule management:

```xml
<group name="local,rootcheck,">
  <rule id="100510" level="0">
    <if_sid>510</if_sid>
    <match>/bin/chfn</match>
    <description>Ignore rootcheck 510 false positive on merged-usr /bin/chfn</description>
  </rule>
</group>
```

Future matching events will now be scored at **level 0**, keeping the dashboard clean without turning off host-based anomaly detection.
