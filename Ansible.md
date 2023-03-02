Command to install ansible on my controller is:

sudo apt install ansible sshpass python3-paramiko
To prepare Linux machines for automation we must add the /etc/sudoers.d/sys265 file, and edit it so the deployer role can use passwordless login. Then we must copy the SSH keys from the controllers to ansible1 and ansible2 machines.

To prepare Windows for automation, we must set the Default Shell for SSH to PowerShell and install OpenSSH server.

Ansible specific configuration files and playbooks:

[ansible.cfg](https://github.com/Annabelly22/SYS265-02/wiki/ansible.cfg) [inventory.txt](https://github.com/Annabelly22/SYS265-02/wiki/inventory.txt) [webmin.yml](https://github.com/Annabelly22/SYS265-02/wiki/webmin.yml) [webmin_ansible.yml](https://github.com/Annabelly22/SYS265-02/wiki/webmin_ansible.yml) [windows_software.yml](https://github.com/Annabelly22/SYS265-02/wiki/windows_software.yml)

You should clearly document the commands used to install ansible on your controller, prepare linux and windows hosts for automation, as well as upload and link your various ansible specific configuration files and playbooks used in the course of this lab.
