For this lab I created a file server for my network. This file server uses windows command line for configuration. I first had to change the IP addresses and add it to my domain using the "sconfig" command.

![image](https://user-images.githubusercontent.com/70775749/96292928-f3e16980-0fb7-11eb-9485-0312d36cf15a.png)

I then had to add the new file server to the list of servers on my domain controller. To do this I right clicked on all servers and then typed in the name of the file server and added it to the list.

![image](https://user-images.githubusercontent.com/70775749/96294056-c4336100-0fb9-11eb-9ae0-23dd2aefba8a.png)

Then I had to add firewall rules that allowed the file server addons for the serer to work properly in the network.

![image](https://user-images.githubusercontent.com/70775749/96296853-f5159500-0fbd-11eb-8710-47dd8621c7c7.png)

To allows all users in the Sales group to access the Sales file share, just add all of the users into the group that has full access to the file share.

![image](https://user-images.githubusercontent.com/70775749/96301502-47a67f80-0fc5-11eb-8839-b6171598284f.png)
