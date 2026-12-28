## 1. Environment Setup
I did this project within an Ubuntu environment using Virtualbox which you can download from here ``` https://www.virtualbox.org/wiki/Downloads ``` and you can get the ISO from here ``` https://ubuntu.com/download/desktop ```.


## 2. System Preparation

Before installing Wazuh, the Ubuntu system was updated using the following commands:

```bash
sudo apt update
sudo apt upgrade -y
```

The Ubuntu version and available system resources were also checked.

## 3. Wazuh Installation

The official Wazuh installation script was downloaded and executed.

```bash

curl -sO https://packages.wazuh.com/production/5.x/installation-assistant/wazuh-install-5.0.0.sh && sudo bash ./wazuh-install-5.0.0.sh -a -id

```

The installation process deployed the Wazuh components.

## 4. Dashboard Access

After installation, the Wazuh dashboard was accessed through a web browser using the Ubuntu virtual machine's IP address.

To check the Virtual Machine's IP address you can input the following command into the terminal:
```bash
ip address show
```
then copy your Ipv4 Address without the subnet.

![IP](Screenshots/IP.png)

Type your Ubuntu IP into the website:

`https://<ubuntu-vm-ip>`

And the following dashboard will appear:

[![Dashboard](Screenshots/Login.png)]

To login into the Wazuh dashboard your installation with already include a username and password at the end of the installer:

![alt text](Screenshots/userpass.png)

After Logging in you have succesfully loaded Wazuh!
![alt text](Screenshots/Wazuh.png)


## 5. Issues Encountered 

In my case i did not have curl on my VM so i used the following command to install it:
```bash
sudo snap install curl # version [YOUR UBUNTU VERSION]
```