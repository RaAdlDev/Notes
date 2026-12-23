THM Rooms:

-Linux fundamentals:
Linux work and its distros work almost the same, shell and command talking, they use pretty basic commands for file management. And the kernel and basic configuration is pretty easy while linux uses a very good sistem 
with only config files that needs to be edited if you want to change something, using terminal editors like nano.
This room was easy because I have already worked with linux, anyways I have some problems in making file partitions in the past but this room is pretty basic.
I enhanced my knowledge and learn more useful commands like grep, cat, less and reading syestem logs.


-Windows and AD fundamentals:
Windows management is completely different from linux, in my eyes it is more complicated and corporative, it has more management features.
I have to admit, I strugled in this room and was a little overwhelming, so much topics and applications, anyways I learned a lot of how windows can manage a company using the Active Directory Domain System, organising by groups 
and persons and customizing the permissions, how a big company can control worker's devices using trees and forest structures. Also I have learned how are the security settings of windows, 
its firewall (I didn't like how low customizable is it ), shadow copies for backups and the importance of the updates.
Now I know that windows is a wonderful OS for large companys and it have lots of tools dedicated to customize security and access references.
I liked this room tough I have strugled a little specially in the recap trying to remember concepts.
I acquired a lot of new knowdelge relating to cybersecurity and company functions in windows that I wasn't aware of.

-Networking:
One of my favorite topics, at first is was completely unknown. I learned what problem does the protocols solve and the function of each one, the OSI model, 
the function of devices like modems, routers, hubs, switchers, firewalls. The software used to scan networks like wireshaark and tcpdump, how to read its data and the importance of secure protocols that use SSL andTLS.
After this room I understand why this is one of the basic topics in cybersecurity, and how protocols allows us to communicate and most important in a secure way.
Finally I used netwaork scanners like nmap and the ones in metasploit.

-Cryptography:
This is one of the most interesting topics, specially RSA algorithm using a very clever key exange of semi prime numbers to create a very secure way to transport info. The hashing that I used to used to use when
I was into backend development and the differents types of hashing, the role that salt plays in this hashes and how  John the Ripper and hashcat tries to guess what is the hashed info, using the famous
rokyou.txt
This was a very complex topic for me, not difficult but complex, mostly because it was very new, but I loved how the info is secured whit only maths and how well it works.
I struggled in the use of the crack tools because it was a little tedious to identify the hash, and defining the correct command sometimes was a little confusing.

-Metasploit:
Metasploit is a wonderful tool, you can search for exploits, payloads, auxiliary tools, evasion etc. Is like having your own library for exploits. The search tool is excelent and there is lots of modules,
I liked the way in how metasploit organises a module, you configure options an just run instead of using interminable flags. Also I learned how to use the metasploit database to make a multi target attack a 
lot more easier. And finally one of my favorite features of this tool, msfvenom, this tool allows you to create payloads, you just specify the type using -p <platform>/<arch>/<agent>/<connection>, then you can 
format the output as a stand alone or a raw format, even it can enode the payload using the -e flag, with msfvenom I created an attack to a vulnerable VM where I created a reverse shell payload with a .elf format,
I retrieve the payload using a wget request to the attack machine that had already a service running, while listening with a handler in the attack box I executed the .elf file, 
as a result I took control with meterpreter.
This room was easy and fun I realized how big are the vulnerabilities of services and devices, and the whide variety of exploits and how customized it could be depending on the payload.
Meterpreter is a payload that resides in memory via DDL injection.
Dynamic Link Libraries: Are files that contain data and commands to share simultaneously on windows. Relaying on this allows meterpreter to bypass a lot of antiviruses.
There are many different versions of meterpreter each designed for a different OS, network transfer protocol or systems inside the target, running the help command is always recommendable because you can find many useful post-exploitation tools, and even load an external module or the python leanguage 
