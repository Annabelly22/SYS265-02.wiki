<h2>Set up a DHCP server in Windows Server 2019 using Server Manager</h2>

* Open Server Manager: Start > Server Manager<br>

* In the left panel, click on "Add roles and features."<br>
* In the wizard, select "Role-based or feature-based installation" and click Next.<br>
* Select the server you want to install the DHCP role on and click Next.<br>
* In the list of roles, select "DHCP Server" and click Next.<br>
* Follow the prompts to install the DHCP server role and any required features.<br>
* After installation is complete, click Close to exit the wizard.<br>
* Open the DHCP Server management console: Start > Administrative Tools > DHCP<br>
* In the console, right-click on the server name and select "Authorize".<br>
* Right-click on the IPv4 node and select "New Scope".<br>
* Follow the wizard to create a new DHCP scope, specifying the IP range and other configuration options.<br>
* After creating the scope, right-click on it and select "Activate".<br>

![image](https://user-images.githubusercontent.com/89802550/216209023-204f3da7-da2c-4273-81d3-4f20fb6c7749.png)


<h3>Enable DHCP traffic through pfSense firewall</h2>

Log in to the pfSense web interface:<br><br>
* Go to Services > DHCP Server.<br>

* In the DHCP Server configuration page, make sure the DHCP server is enabled.<br>
* In the same page, under "Server Interfaces", make sure the correct network interface is selected. This is the interface through which the DHCP server will offer IP addresses.<br>
* Go to Firewall > Rules.<br>
* In the firewall rules page, find the rules associated with the network interface selected in step 4, and make sure there is a rule allowing incoming DHCP traffic.<br>
* If there is no rule allowing DHCP traffic, you can create one by clicking the "Add" button and selecting "Pass" as the action, "UDP" as the protocol, and "67:68" as the destination port range. Also, set the source to "Any".<br>
* Save the changes and apply the changes.<br>

![image](https://user-images.githubusercontent.com/89802550/216208166-a5ffa628-967d-42bb-a7ec-4b6eb69e3313.png) 

![image](https://user-images.githubusercontent.com/89802550/216207725-527b81d0-e585-4706-82ba-9dc6b4abe6eb.png)

Make changes to the firewall interface through pfsense:<br><br>
![image](https://user-images.githubusercontent.com/89802550/216207446-f82dcf90-c46c-4774-b2ce-37373b0dffa1.png)

This is how a windows system (i.e wks01) should look when you are done:
![image](https://user-images.githubusercontent.com/89802550/216205752-f8a93071-61eb-4ca4-9f42-9918ab4851ac.png)

