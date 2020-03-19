The vSR Scraper Program requires the use of SSH Proxy through the Jumpserver, therefore we need to establish a key exchange between the local machine executing the script and the Jumpserver.

## Things to note before you begin:
*  When you create the ssh key, accept the defaults by just hitting ENTER until you see the key's random art image.
*  Do not set a password to encrypt your key. 
*  When you are ready to run the copy-id command, simply replace USERNAME by the default username of the Jumpserver and the IP of the jumpserver. It will prompt you for a password after, which you need to successfully log into in order to complete the process. This is the default password to the jumpserver found in the vSIM documentation file in SharePoint.

## Open the WSL Ubuntu instance.

* cd ~/.ssh
* ssh-keygen -t rsa
* ssh-copy-id USERNAME@JUMPSERVER-IP

Verify you can log into the Jumpserver without a password, by "ssh user@jumpserver-ip"