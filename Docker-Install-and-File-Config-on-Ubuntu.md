<h2>Setting up your Docker System</h2>
The following steps go over setting up DNS records, hostname, domain suffix, named sudo user, and disable remote root SSH via Ubuntu with netplan:<br><br>

1. <h3>Set up DNS records:</h3><br>
<li>Open the /etc/netplan/01-netcfg.yaml file with your favorite text editor.</li>

<li>Add a new DNS server by adding the following lines under the "nameservers" section:</li>

<code>nameservers:
  addresses: [your DNS server IP address]</code>

<li>Save and close the file.</li>

<li>Run the following command to apply the changes:</li><br>
<code>sudo netplan apply</code>

2. <h3>Set up hostname:</h3><br>

<li>Open the /etc/hostname file with your favorite text editor.</li>
<li>Replace the current hostname with your desired hostname.</li>
<li>Save and close the file.</li>
<li>Run the following command to apply the changes:</li><br>
<code>sudo hostnamectl set-hostname [your desired hostname]</code>

3. <h3>Set up named sudo user:</h3>
<li>Create a new user with sudo privileges by running the following command:</li>
<code>sudo adduser [new username]</code>
<li>Add the new user to the sudo group by running the following command:</li>
<code>sudo usermod -aG sudo [new username]</code>

4. <h3>Disable remote root SSH:</h3><br>
<li>Open the /etc/ssh/sshd_config file with your favorite text editor.</li>
<li>Find the line that reads "PermitRootLogin yes" and change it to "PermitRootLogin no".</li>
<li>Save and close the file.</li>
<li>Run the following command to apply the changes:</li><br>
<code>sudo service ssh restart</code><br>

5. <h3>Update cloud.cfg </h3><br>
After changing the hostname on an Ubuntu system, the cloud configuration file (cloud.cfg) should be updated to save the new hostname, you can follow these steps:

<li>Open the cloud configuration file (cloud.cfg) with your favorite text editor. The file is usually located in the /etc/cloud/ directory.</li>

<code>sudo nano /etc/cloud/cloud.cfg</code><br>
<li>Look for the following line in the file:</li>
<code>preserve_hostname: false</code><br>
<li>Change the value of "false" to "true" to ensure that the current hostname is preserved on reboot.</li>
<code>preserve_hostname: true</code><br>
<li>Save the changes to the file.</li>

<li>Verify that the new hostname is saved by running the following command:</li><br>

<code>sudo cloud-init query ds.meta_data.hostname</code><br>
This should return the new hostname that you've set.

Updating the cloud configuration file will only preserve the current hostname on reboot. If you change the hostname again, you'll need to update the file again to ensure that it's preserved.

<h2>Install and Use Docker on Ubuntu</h2>
Docker is a popular open-source platform that allows you to create, deploy, and run applications in containers. Containers are a lightweight way of packaging software applications along with their dependencies and libraries to ensure that they run consistently across different environments.The following link walks through setting up docker on ubuntu:<br>


https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

<h3>Install Docker Compose</h3><br>
<p>Docker Compose is a tool for defining and running multi-container Docker applications. It allows you to define a set of related Docker containers and their configuration in a single file, known as a Compose file. With a Compose file, you can specify the containers, networks, volumes, and environment variables required to run a complete application.</p><br>

<p>Using Docker Compose, you can define all of the components of your application in a single file, making it easy to deploy and manage your application. Docker Compose is often used for developing and testing applications locally, but it can also be used to deploy applications to production environments.The following link walks through setting up docker-compose:</p><br>

 https://www.digitalocean.com/community/tutorials/how-to-install-and-use-docker-on-ubuntu-20-04

<strong>Link for Creating a Wordpress Wiki on Ubuntu running Docker:</strong><br>
https://github.com/docker/awesome-compose/tree/master/wordpress-mysql 
