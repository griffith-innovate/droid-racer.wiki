* The Jetson has login credentials as follows: username - `ubuntu`, password - `ubuntu` 
* The Jetson is running Linux4Tegra revision 21. (L4TR21)

# Sharing an internet connection
After Ethernet patching the Jetson to a Windows machine: on the Windows machine, navigate to "Control Panel\Network and Internet\Network Connections", ensure the Ethernet connection is enabled and the connection to the internet is enabled. On the connection to the internet > Properties > Sharing, tick "Allow other network users..." and choose "Home networking connection:" = to the Ethernet connection to the Jetson. This will allow the Jetson to share your internet connection. 