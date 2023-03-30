
<h2>Setting up your environment</h2>

To build a server environment consisting of a routed network (LAN and WAN) as well as introduce Server 2019 Desktop and Core and the systems required to manage them, you will need to follow these steps:

	• Configure FW01, a pfSense router + firewall + gateway, to route traffic between your private network and your public network. Use your unique public IP address assigned via on the Canvas home page.

	• Configure the virtual network for fw01 and pfSense similarly as you did during SYS255. Make sure to use your assigned IP for WAN and 10.0.5.2/24 for LAN. The WAN upstream gateway address is 10.0.17.2

	• Configure wks01, the Windows 10 system, by adding a new Local Named Administrator account and setting a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface). Give your system a hostname of wks01-yourname.

	• Configure AD01, the Server Core machine, by changing and recording the new administrator password. Use sconfig to configure the following: Network Settings (IP: 10.0.5.5, Netmask: 255.255.255.0, Gateway: 10.0.5.2, Preferred DNS: 10.0.5.2), Computer Name: ad01-yourname and manual Windows Update.

	• Use powershell to install Active Directory and create a new Forest with a Domain Name of yourfirstname.local (not hermione.local) on AD01.

When done, your Windows 10 system, WKS01, should be able to ping your LAN's default gateway 10.0.5.2 and resolve and ping google.com.

<h2>Environment configuration </h2>
<h3>Configuring FW01</h3>
To configure the FW01 firewall which is the pfSense router, firewall as well as the gateway that routes traffic between the private network and your public network. In the system setting configuration before switching on the FW01 VM two network interfaces are enabled. The first network adapter is assigned to WAN and the second is assigned to the LAN-your name network.  When configuring the ip and network addresses in the firewall terminal, the following apply:<br><br>

VLANs are not used
VMX0/em0 and VMX1/em1 are WAN and LAN respectively<br>
The WAN interface will be set to the preferred IP, while the LAN IP will be set to 10.0.5.2/24<br>
The WAN upstream gateway address should be set.<br>
IPv6 on WAN and LAN will not be used.<br>
The firewall for DHCP on the LAN will not be used for now.<br>

This link provides more information on settings up the firewall VM:<br>
https://drive.google.com/file/d/1a-Kwc611NmL5LO5RuOpHpx0TWYslicZX/view?pli=1 

To finish configuring the firewall, you will need to go to a GUI which in this case would be wks01-annabel.

<h1>Configuring WKS01-ANNABEL</h1>
Your VM should only be connected to the LAN. Turn your wks01 VM on and open up a console. This may take some time the first time you
launch the VM. Go ahead and configure the VM. From IPV4 Properties on the ethernet, you can set the IP, subnet, default gateway, and DNS. The wks01 system at this point will not be connected to the internet, the firewall FW01(Pfsense) needs to be configured from a browser on the system to make this happen.

<h2>Configuring FW01(Pfsense) within WKS01</h2>
On the WKS01, navigate to fw01's IP LAN IP address which takes you to the FW wizard and (bypass any certificate warning)Navigate to https://10.0.5.2 and login using admin/pfsense. The default username/password is admin/pfsense. The following are screens where you need to change the default:<br><br>

<img width="634" alt="image" src="https://user-images.githubusercontent.com/89802550/215869434-87b21f7b-acb8-4726-8c78-510fa9b6c53b.png">

<img width="629" alt="image" src="https://user-images.githubusercontent.com/89802550/215869714-b7679819-17b2-4b40-bc7d-ab77b0955312.png">

<img width="628" alt="image" src="https://user-images.githubusercontent.com/89802550/215869791-7c98b0f1-123f-4814-aff2-3a99c7c9bc3d.png">
 
<br><br>
<h2>Getting WKS01 up and Running</h2>
To set up the WKS01 system on start up, the following should be done:<br>
Go through the normal configuration steps:<br>
* During 1st boot, the setup asks to “Connect Now to Save Time Later” > Select No<br>
* Username: yourname (you may need to add a new local administrative user)<br>
* Adjust your privacy settings by turning everything off when prompted<br>
* Give wks01 a static IP address of 10.0.5.100, netmask of 255.255.255.0 and a gateway and DNS of 10.0.5.2 (your fw01 LAN interface).  <br>
* Give your system a hostname of wks01-yourname.<br>

## Setting up 2019 Server Core via Windows Command Line

(https://learn.microsoft.com/en-us/windows-server/administration/server-core/server-core-sconfig)