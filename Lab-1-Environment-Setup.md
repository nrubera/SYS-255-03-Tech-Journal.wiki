For this lab I configured my personal network on the cyber.local network. For this I had to configure the WAN/LAN IP addresses within my PFsense firewall VM. For this I used the menu options and then input the IP addresses given to me from the spreadsheet. After setting up those addresses, I booted up my windows work station and configured the IP addresses manually rather than using the automatic ones from Windows. I then went onto google to access the PFsense GUI by entering 10.0.5.2 and logging in.

Some useful terms from this lab:

[pfSense](https://www.pfsense.org) is a very popular open source firewall that you can use for networks.

[Tracert](https://support.microsoft.com/en-us/help/314868/how-to-use-tracert-to-troubleshoot-tcp-ip-problems-in-windows) is a command within Windows used trace the route a packet takes from one IP address to another and it shows you all the "stops" on the way to its destination

[Powershell](https://docs.microsoft.com/en-us/powershell/scripting/overview?view=powershell-7) is a tool within Windows that is essentially a better version of command line that can be used for scripting along with all the standard command lines commands.