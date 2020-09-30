Changing Linux file permissions is useful and fairly easy to do. In this instance I had two groups, marketing, and management. I first had to create two groups, one for marketing and one for management. 

![image](https://user-images.githubusercontent.com/70775749/94706510-46602c00-0310-11eb-925b-2514a9bf04fd.png)

![image](https://user-images.githubusercontent.com/70775749/94706552-54ae4800-0310-11eb-93c2-d05dfcca8764.png)

Once the groups are created, you must add users to the groups. This can be done with the following command:

![image](https://user-images.githubusercontent.com/70775749/94706717-8d4e2180-0310-11eb-8b32-ea405981cff5.png)

To change the group that owns a directory you would use this command, for this example it is the management group:

![image](https://user-images.githubusercontent.com/70775749/94706987-e4ec8d00-0310-11eb-81b2-665e7ed45e69.png)

Changing what permissions a group has in a directory can be done with the following command:

![image](https://user-images.githubusercontent.com/70775749/94707721-c4710280-0311-11eb-88ad-8c9a61dac2de.png)

The "g" in this instance stands for gorup and the letter after the "+" stands for what permissions that you want to change w = write r = read x = execute

