Securing SSH is fairly straight forward. First you must open the /etc/ssh/sshd_config file using a text editor. Once you do that you want to navigate a page or two in until you find the file listed below:

![image](https://user-images.githubusercontent.com/70775749/94711186-cb9a0f80-0315-11eb-956d-3cb02f8970de.png)

Once you find it, change the PermitRootLogin form "yes" to "no". After that add a lone below that says "#AllowUsers username", replace username with a user you have on the machine so you do not accidentally lock yourself out of the machine.
