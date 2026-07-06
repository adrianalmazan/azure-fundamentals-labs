# Lab 01 - Azure Virtual Machine

## Objective

Deploy and configure an Ubuntu virtual machine in Microsoft Azure and access it remotely using SSH.

---

## Azure Services Used

- Resource Group
- Virtual Machine
- Virtual Network (VNet)
- Public IP Address
- Network Security Group (NSG)

---

## Steps

1. Create a Resource Group.
2. Deploy an Ubuntu Virtual Machine.
3. Configure the virtual network and security rules.
4. Allow inbound SSH traffic (port 22).
5. Connect to the virtual machine using SSH.
6. Install and configure Nginx.
7. Verify the web server from a web browser.

---

## Screenshots

### Resource Group

![Resource Group](images/01-resource-group.png)

### Virtual Machine Deployment

![Virtual Machine](images/02-vm-created.png)

### SSH Connection

![SSH Connection](images/03-ssh.png)

### Nginx Installed

![Nginx Installation](images/04-nginx.png)

### Web Server Running

![Nginx Web Page](images/05-nginx-browser.png)

---

## Skills Demonstrated

- Deploying Azure Virtual Machines
- Configuring Network Security Groups
- Remote administration with SSH
- Basic Linux server management
- Installing and validating a web server

---

## What I Learned

- How Azure Virtual Machines are deployed and managed.
- How Network Security Groups control inbound traffic.
- How to securely connect to a Linux server using SSH.
- How to install and verify a web server on Ubuntu.