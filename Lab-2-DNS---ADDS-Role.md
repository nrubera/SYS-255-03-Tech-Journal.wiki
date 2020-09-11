For this lab, I setup and configured a domain server for my network. To do this I first booted up my Windows Server 2019 VM and cabled it into my network. After doing that I booted it up and accessed the "Server Manager" app through the search feature. Inside this app I configured the server name and also the IPv4 settings; configured server name and Ethernet:
![Capture](https://user-images.githubusercontent.com/70775749/92958066-977aaf80-f437-11ea-8a7c-8fcedae38948.PNG)

Setting the server as a domain controller required me to promote it through the server manager app. To do this I had to add a new forest since this is a new domain and nothing inside of it has been configured. I ran into a DNS error due to the fact that this domain will be ran and operated locally. This error wasn't a big deal because the domain is hosted locally, I was able to disregard the message. 

Adding a DNS record for the controller required me to open up he DNS manager in order to access the DNS configuration.
![image](https://user-images.githubusercontent.com/70775749/92962378-e11ac880-f43e-11ea-8a50-c2bdf083521a.png)

Once inside of the DNS manager I added a new Reverse Lookup Zone to allow myself to add a Forward Lookup Zone for my firewall so I can successfully ping it form the domain controller.

Creating and adding a user profile to the domain controller as an admin was done by navigating to the Active Directory menu for the server and then under the "Users" tab, adding a new user. Once I added the new user, I added it to the Domain Admins group.

![image](https://user-images.githubusercontent.com/70775749/92962923-ae250480-f43f-11ea-8cbb-bc03b6a5f9f6.png)

After adding the DNS Zones it allowed me to use nslookup for my DNS server which gave me the full name of my pfSense firewall.

![image](https://user-images.githubusercontent.com/70775749/92963327-428f6700-f440-11ea-84e8-628937de58a4.png)

Once I was on my Windows workstation, I was able to change the name of the system to match what I have in my domain controller and from there I was able to join the domain from my Windows system.

![image](https://user-images.githubusercontent.com/70775749/92964382-fcd39e00-f441-11ea-88a8-2c227990dfa6.png)

