After you have WSL setup with the SSH Configuration and key pairs established, you are ready to clone the vSR Application and 
run a log through the program.

* Open the Ubuntu WSL instance.

Change directory to your C:/drive

* cd /mnt/c

Use GIT to CLONE the program from GITHUB.

* sudo git clone https://github.com/h4ndzdatm0ld/vSR-Scraper.git

Once successfully cloned, change into the new directory downloaded to your C drive.

* cd vSR-Scraper/vsr_scraper/

Open File Explorer to this directory in order to paste a .log file and run the program.

* explorer.exe .

Right click on the vSR_Scraper.py file and 'Open with' Notepad or whatver text editor you have installed. 
At about line # 26, you will need to change the text in quotes for JumpServer IP address and the User and Password. You can find this information on the vSIM SIM info guide. 

Make sure to also change the text in quotes for vsr. Please put in the IP Address of the far-end vSR you want to run the scripts against. You can find the correct IP addresses for the vSR in sharepoint in the vSIM SIM Info guide.

A window should automatically open. Paste the .LOG file you captured from your MLS or HUB router into the directory.
Now, go back to your WSL Ubuntu and run the following command:

* python3 vSR_Scraper.py

There will be some output displayed on the screen letting you know that the folders necessary are not present. This is because this is your first time running the application. Ignore it and let the program finish running through the entire process. Once completed, you can log into the vSR through normal methods - either by following the guide I put out on using SSH PROXY through SecureCRT or by using the correct ALIAS through the JumpServer. 
At this point, you can test your scripts against the simulated HUB or MLS Router running on the vSR.