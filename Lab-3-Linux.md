In the lab for this week I configured and cabled in my DHCP box running on CentOS (Linux). I first had to configure my addresses in the box to make it fully connect to my network. I also made my own user for the box so I don't have to use the root user. Once all the addresses were setup, I tested the connection by pinging Google.com, my pfSense firewall , and my domain controller.

![image](https://user-images.githubusercontent.com/70775749/93630873-b5f12580-f9b8-11ea-8f81-704f6eb618ca.png)

I then added the DHCP box into the DNS zone on my domain controller to allow me to ping the DHCP box by name rather than just IP.

![image](https://user-images.githubusercontent.com/70775749/93631906-67dd2180-f9ba-11ea-895f-383fbb2fbafb.png)

![image](https://user-images.githubusercontent.com/70775749/93775653-b247e380-fbf0-11ea-8964-382985a738f7.png)

Using the ssh command in Powershell allowed me to remotely access my DHCP box on my network, I was also able to send commands to it from the remote access point.

**Useful Commands for Linux**

History: "history | -n (num)" is used to list an x amount of recent commands run on the machine

Ls: "ls -1" is used to list files and directories on the machine

History D: "history -d (line)" is used to delete a specific line(s) in the bash history

History C: "history -c" is used to delete the entire bash history

