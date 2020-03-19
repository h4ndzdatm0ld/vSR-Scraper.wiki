This program requires the user to have PIP3, GIT, Netmiko and of course Python3.

Once you have loaded WSL onto your machine, open it up and run the update/upgrade.

* sudo apt-get update
* sudo apt-get upgrade

Once the updates are completed, run the following:

* sudo apt-get install git
* sudo apt-get install python3
* sudo apt-get install python3-pip
* sudo pip3 install netmiko

At this point you are finished setting up the WSL environment. Now, make sure the SSH Config file and RSA Key Exchange is in place, if that hasn't been done yet. See SSH Configuration File page for more details.