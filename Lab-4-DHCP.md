This week, my main goal was to establish a way to securely SSH into my DHCP box. Using Powershell worked but is extremely insecure. Using a program called PuTTY on my domain controller allowed me to accomplish this goal.

![image](https://user-images.githubusercontent.com/70775749/94471272-daa68380-0196-11eb-8f2b-f494f2b7c149.png)

This is the config file for the secure SSH connection to my DHCP box from my domain controller. When you initiate the connection and it is established you will be prompted to login using a username and password as shown below.

![image](https://user-images.githubusercontent.com/70775749/94471710-9c5d9400-0197-11eb-941c-55c593b9c383.png)

Next up was to configure DHCP services, for this I had to use the sudo -i command to create a new config file for the service. Once I created the file I edited it using the nano text editor due to the fact that I kept running into an error when trying to use vi. I configured all the addresses for the DHCP server. Once I made my changes to the file I pressed Ctrl and X to exit the editor and was prompted to save and pressed "y" to do so.

![image](https://user-images.githubusercontent.com/70775749/94472919-776a2080-0199-11eb-930f-8eea6741fdff.png)

When you edit a service you always want to restart it for the changes to take effect. I did that on the new dhcp service and I also checked the status of it after starting the service.

![image](https://user-images.githubusercontent.com/70775749/94473511-41796c00-019a-11eb-8568-e7cb56c64a90.png)

I then had to add the new service to the firewall to give it permissions to allow incoming DHCP requests. Without giving it firewall permissions it would not work properly if at all.

![image](https://user-images.githubusercontent.com/70775749/94474124-3115c100-019b-11eb-94b4-727517673097.png)

Changing the IPv4 settings on my Windows workstation to automatically obtain addresses changed the IP address to one given by the DHCP server on a temporary lease, creating a dynamic IP address.

![image](https://user-images.githubusercontent.com/70775749/94474914-5ce57680-019c-11eb-8c1f-c86d33ac41e4.png)
