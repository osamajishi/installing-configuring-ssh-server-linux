# Installing and Configuring an OpenSSH Server on Ubuntu Linux

## Objective

Provision an Ubuntu 24.04 LTS virtual machine in Azure, install and configure the OpenSSH server, allow SSH through the host firewall, and validate remote SSH access.

## Resources Created

- Ubuntu 24.04 LTS virtual machine `myVM` in East US, Standard B2s
- Virtual network `vnet-eastus-1` with address space `172.16.0.0/16` and subnet `snet-eastus-1` (`172.16.0.0/24`)
- Public IP address `20.42.8.173` and private IP address `172.16.0.4`
- Network security group `myVM-nsg` with inbound SSH on port 22 and HTTP on port 80
- Network interface `myvm697` and public IP address resource `myVM-ip`

![Resource group resources](images/01-resource-group-resources.png)

## Implementation

### 1. Deploy the Ubuntu virtual machine

Deployed `myVM` running Ubuntu 24.04 LTS on Standard B2s in East US, connected to `vnet-eastus-1/snet-eastus-1` with private IP address `172.16.0.4` and public IP address `20.42.8.173`.

![Ubuntu virtual machine](images/02-ubuntu-virtual-machine.png)

### 2. Update the system packages

Connected to the virtual machine and ran `sudo apt update && sudo apt upgrade -y` to update the package lists and installed packages.

![Update packages](images/03-update-packages.png)

### 3. Install the OpenSSH server

Ran `sudo apt install openssh-server` to install the OpenSSH server package.

![Install OpenSSH server](images/04-install-openssh-server.png)

### 4. Start and enable the SSH service

Started the SSH service with `sudo systemctl start ssh` and enabled it at boot with `sudo systemctl enable ssh`, which created the systemd service symlinks.

![Start and enable SSH service](images/05-start-enable-ssh-service.png)

### 5. Verify the SSH service status

Checked the service with `sudo systemctl status ssh`. The `ssh.service` unit was loaded, enabled, and active (running), listening on port 22.

![SSH service status](images/06-ssh-service-status.png)

### 6. Allow SSH in the host firewall

Ran `sudo ufw allow ssh` to allow incoming SSH traffic through the Uncomplicated Firewall. The IPv4 and IPv6 rules were updated.

![Allow SSH in UFW](images/07-allow-ssh-ufw.png)

## Validation

Connected to `myVM` with PuTTY and reached the Ubuntu shell. A direct SSH connection to the public IP address `20.42.8.173` also succeeded, showing the Ubuntu 24.04.5 LTS welcome message with private IP address `172.16.0.4` on `eth0`, confirming end-to-end SSH access.

![PuTTY SSH session](images/08-putty-ssh-session.png)

![Verify SSH login](images/09-verify-ssh-login.png)

## Key Learnings

- Deploying an Ubuntu virtual machine in Azure with network security group rules
- Updating packages with APT
- Installing the OpenSSH server package
- Starting, enabling, and checking services with `systemctl`
- Allowing SSH traffic with UFW
- Validating remote access with PuTTY and SSH
