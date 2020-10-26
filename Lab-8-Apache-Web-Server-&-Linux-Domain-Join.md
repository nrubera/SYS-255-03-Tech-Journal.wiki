To get the Apache Web Server to work I first had to install the httpd packages through the Linux yum command. Once those were installed, I had to update the firewall settings in order to open up the required ports for the web server.

![image](https://user-images.githubusercontent.com/70775749/97229061-2c4e2800-17ae-11eb-8ef6-cb70522ef2b5.png)

Doing this will get the web page up and running at a bare bones level. There is a default welcome page given to allow the creator to test and make sure the web page is working properly.

![image](https://user-images.githubusercontent.com/70775749/97229197-599ad600-17ae-11eb-9493-27a9e87ee47a.png)

Joining the Linux box to the domain required two commands: 
1. sudo yum install realmd samba samba-common oddjob oddjob-mkhomedir sssd

2. realm join --user=your-domain-admin-username@yourdomain.local yourdomain.local

One you run those commands you can use the command listed below to verify that it has joined your domain properly.

![image](https://user-images.githubusercontent.com/70775749/97229431-c3b37b00-17ae-11eb-854b-3d59b8b56ecd.png)


