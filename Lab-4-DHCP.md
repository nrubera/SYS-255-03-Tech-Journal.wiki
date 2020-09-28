This week, my main goal was to establish a way to securely SSH into my DHCP box. Using Powershell worked but is extremely insecure. Using a program called PuTTY on my domain controller allowed me to accomplish this goal.

![image](https://user-images.githubusercontent.com/70775749/94471272-daa68380-0196-11eb-8f2b-f494f2b7c149.png)

This is the config file for the secure SSH connection to my DHCP box from my domain controller. When you initiate the connection and it is established you will be prompted to login using a username and password as shown below.

![image](https://user-images.githubusercontent.com/70775749/94471710-9c5d9400-0197-11eb-941c-55c593b9c383.png)