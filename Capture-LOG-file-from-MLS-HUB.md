This page will outline how to capture a log file from the MLS or HUB router.

Establish VPN connectivity and log into RAS/SANE and into the desired market.

Once you have logged into the correct MLS or HUB router via SecureCRT, highlight and copy the hostname of the MLS so that you have the name ready to paste when you save the log file.

Hover to the top left of SecureCRT and do the following:
> NOTE: Make sure you do not select 'RAW LOG'.

* File
* Log Session (A file explorer box will open. Select the location in which you want to save your log file.)
* Under file name: Paste the name of the node followed by .log (MLS-or-HUB-NAME.log)
* Hit Save.

On the MLS Router:

* environment no more
* environment time-stamp
* admin display-config
* logout

Exit out of SecureCRT. You are now ready to drag the .log file into the vSR scraper directory and run the program!