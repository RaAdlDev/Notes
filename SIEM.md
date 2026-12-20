# What went wrong?
First I had a problem with the clipboard because it wasn't working with my main machine clipboard, I checked the bidirectional settings and nothing changed, it was one of my firsts times using Virtual Box
so I needed to do some research, after a long time I find that the problem was the missing VM aditions image inside the machine, it was settled up in empty, I noticed when I wanted to update it and the folder /mnt/cdrom
was empty, so I simply went to the storage settings of the machine and changed the empty spot for the additions .iso image.
I strugled a lot in setting up the agent in the target machine, I had to edit the ossec config file becausae it wasn't pointing to the server IP, also I was fighting with a command and finally I realize that I had
an extra ~ that was screwing the path to the file. Also I didn't knew that I need different devices one for the server and another as the target and I was trying to connect an agent in the same server, so I use docker
in my main machine to host the server and a ubuntu vm as the target.

In the next day that I tried to deploy the agents again, the deployment failed, it wasn't connecting to the Docker server, the systemctl was successful but somehow it keept failing so I checked the container connectionand finally after some time wasted I realized that the IP adress was wrong, I used a host-only virtual adapter IP, and not the local LAN IP

#Exploring:
First I ran a hydra attack over ssh to the target: hydra -l <user> -P rockyou.txt ssh://<IP-TARGET> and inmediatly the SIEM detected it as a mid severity with a rate of 8 and as a brute-force attack
<img width="1477" height="755" alt="failed ssh" src="https://github.com/user-attachments/assets/23b4f048-9386-429a-8d36-7f5e8960aa12" />


After that I ran an nmap scan using tcp connections: nmap -sT <IP-TARGET>/24 and this was targeted in the SIEM as a low severity with a rating of 4, and also consulting in statics the tcp sessions they were reporting a large amount of tcp connections
<img width="1497" height="715" alt="After nmap scan" src="https://github.com/user-attachments/assets/004e875e-7bc2-4873-9ac2-2130acadf347" />
<img width="1887" height="832" alt="Logs after a scan" src="https://github.com/user-attachments/assets/d4420c92-36aa-499e-8683-e9171f0e8ac9" />


Then I simply created a new user, and the SIEM detected it as a mid severity, adding it to the threat hunting space along the shh attempts, the SIEM was detecting a massive brute-forcing attack.

<img width="467" height="215" alt="failed logins" src="https://github.com/user-attachments/assets/fb7e39e2-affd-4677-8802-30126520a8b7" />

<img width="777" height="447" alt="Multiple failed logins" src="https://github.com/user-attachments/assets/5310f3b7-5bbb-4a83-964c-ea4a381cde64" />

When creating a new user the SIEM registered it as a mid severity threat
<img width="1387" height="847" alt="User added log" src="https://github.com/user-attachments/assets/056639a0-7aea-4e94-8ba5-d08323d83c3e" />


# False positive
Suddenly a false positive reached my SIEM while trying to pull the File Integrity Monitoring, a false trojan, it fired because it found matching string with known ubuntu regexes, but to declare it as a false 
positive I nededed to prove it that indeed it was false. The alert was a trojan alert from the wazuh manager with a severity of 7, rootckeck rule 510. 

<img width="1495" height="851" alt="false positive of trojan" src="https://github.com/user-attachments/assets/7753381b-5dc6-4115-9a67-a175448fdce6" />


-First I run ls -ld /bin /usr/bin → /bin -> usr/bin 
  that confirmed that /bin is a shortcut to usr/bin
-Then I checked to which package it belongs using dpkg -S /usr/bin/chfn → passwd: /usr/bin/chfn:
-It confirmed that it was a package from passwd
-Finally I check if the file was modified using: dpkg -V passwd The empty output confirmed that I was right, it was a false positive:
  vboxuser@Ubuntu:~$ dpkg -V passwd
  ls -ld /bin /usr/bin
  lrwxrwxrwx 1 root root     7 Apr 20  2026 /bin -> usr/bin
  drwxr-xr-x 2 root root 53248 Dec 19 22:15 /usr/bin

Action taken:
 Rather than disabling globally rootcheck I suppressed it from: /var/ossec/etc/rules/local_rules.xml, using the rule management of wazuh.
 <group name="local,rootcheck,">
  <rule id="100510" level="0">
    <if_sid>510</if_sid>
    <match>/bin/chfn</match>
    <description>Ignore rootcheck 510 false positive on merged-usr /bin/chfn</description>
  </rule>
</group>

Now a similar event will be ruled as 0 severity.
