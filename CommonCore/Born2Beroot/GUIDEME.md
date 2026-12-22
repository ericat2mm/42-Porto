<h1 align="center"> 🐧 Born2BeRoot </h1>
<h1 align="center"> 🖥️ Installation & Configuration Guide </h1>

<h2> 1️⃣ Introduction</h2>

This guide documents the installation and configuration process of the Born2BeRoot project, part of the 42 Common Core curriculum.

The goal is to set up a secure Debian-based virtual machine while learning the fundamentals of Linux system administration, user management, SSH configuration, firewall rules, password policies and system monitoring.

The commands in this guide assume that Debian is already installed and that you have access to the root account.

---------------------------------------------------------

<h2> 2️⃣ Installing and Configuring Users and Groups</h2>

<h3> → Access the root account and install sudo</h3>
🚨 We need to be logged in as root

* To perform the initial installation, log in as root:
  `su`
* Update the package list and install sudo:
  `apt update` `apt install sudo`

A system restart is not normally required after installing sudo.

However, users must log out and log back in for new group memberships to take effect.

<h3> → Create a new user</h3>

* Replace <username> with the desired username:
`adduser <username>`
  - Follow the instructions to configure the account and password.

<h3> → Create the user42 group </h3>

`addgroup user42`

<h3> → Add the user to the required groups </h3>

* Add the user to the user42 group:
`adduser <username> user42`

* Add the user to the sudo group:
`adduser <username> sudo`

<h3> → Verify group membership </h3>

`groups <username>`

  - The output should include both user42 and sudo.

------------------------------------------------

<h2> 3️⃣ Installing and Configuring SSH </h2>

SSH (Secure Shell) provides an encrypted connection between machines and allows remote access to the virtual machine.

<h3> → Update the package repositories </h3>

`sudo apt update`

<h3> → Install OpenSSH Server </h3>

`sudo apt install openssh-server`

* Check whether the SSH service is running:
`sudo service ssh status`

<h3> → Configure the SSH server </h3>

* Open the SSH server configuration file:
  `sudo nano /etc/ssh/sshd_config`
* Configure the following diretives:
  `Port 4242`
  `PermitRootLogin no`
* These settings:
  - Change the SSH server listening port to 4242.
  - Disable direct root login through SSH.

Make sure the directives are uncommented and that no conflicting settings override them.

✏️ /etc/ssh/sshd_config controls the SSH server.

✏️ /etc/ssh/sshd_config controls the SSH client and does not need to be modified to change the server's listening port.

<h3> → Restart and verify SSH </h3>

`sudo service ssh restart`
`sudo service ssh status`

* The SSH service should be active after the restart.

----------------------------------------------

<h2> 4️⃣ Installing and Configuring UFW </h2>
UFW (Uncomplicated Firewall) is a firewall management tool that simplifies the configuration of network traffic rules.

<h3> → Install UFW </h3>

`sudo apt install ufw`

<h3> → Allow connection through port 4242 </h3>

Since SSH is configured to use port 4242, allow incoming connections through that port:
`sudo ufw allow 4242`

<h3> → Enable the firewall </h3>

`sudo ufw enable`
- Allowing the SSH port before enabling the firewall helps prevent losing remote access.

<h3> → Verify the firewall configuration </h3>

`sudo ufw status`

* For additional details:
  `sudo ufo status verbose`
  - The firewall should be active, and port 4242 should be allowed.

--------------------------------------------------

<h2> 5️⃣ Configuring Sudo Security Policies </h2>
Sudo can be configured with additional security restrictions and logging options.

<h3> → Create the sudo log directory </h3>

`sudo mkdir -p /var/log/sudo`

<h3> → Create and edit the sudo configuration file </h3>
Use visudo to create and safely edit the configuration files:

`sudo visudo -f /etc/sudoers.d/sudo_config`
* Add the following directives:
  ```
  Defaults passed_tries=3
  Defaults badpass_message="Wrong Password"
  Defaults logfile="/var/log/sudo/sudo_config"
  Defaults log_input, log_output
  Defaults requiretty
  Defaults secure_path="/usr/local/sbin:/usr/local/bin:/usr/bin:/sbiin:/bin:/snap/bin"
  ```
* These directives configure the following security measures:
  
| Directive             | Description                                                      |
|-----------------------|------------------------------------------------------------------|
| passwd_tries=3        | Limits password attempts to three.                               |
| badpass_message       | Displays a custom message when an incorrect password is entered. |
| logfile               | Defines the file used to store sudo logs.                        |
| log_input, log_output | Enables logging of command input and output.                     |
| requiretty            | Requires a terminal to execute sudo commands.                    |
| secure_path           | Defines the directories searched for executable commands.        |

Save and exit.
Visudo checks the syntax before accepting the changes.

-----------------------------------------------------------------------

<h2> 6️⃣ Configuring Strong Password Policies</h2>
Password policies help enforce stronger passwords and define password expiration rules.
<h3> → Configure password expiration </h3>

* Open the login definitions file:
  `sudo nano /etc/login.defs`
* Configure the following values:
  ```
  PASS_MAX_DAYS 30
  PASS_MIN_DAYS 2
  PASS_WARN_AGE 7
  ```

| Settings      | Description                                                        |
|---------------|--------------------------------------------------------------------|
| PASS_MAX_DAYS | Maximum number of days a password remains valid.                   |
| PASS_MIN_DAYS | Minimum number of days before a password can be changed again.     |
| PASS_WARN_AGE | Number of days before expiration when the user receives a warning. |

* These settings apply by default to newly created accounts. Existing accounts may need to be updated separately using `chage`.

<h3> → Install the password quality module </h3>

`sudo apt update`
`sudo apt install libpam-pwquality`
* This module provides password complexity checks through PAM (Pluggable Authentication Modules).

<h3> → Configure password complexity </h3>

* Before editing the PAM configuration, create a backup:
  `sudo cp /etc/pam.d/common-password /etc/pam.d/common-password.bak`
* Open the configuration file:
  `sudo nano /etc/pam.d/common-password`
* Locate the existing pam_pwquality.so line and add the following options to it preserving the existing module configuration:

  `minlen=10 ucredit=-1 dcredit=-1 lcredit=-1 maxrepeat=3 reject_username difok=7 enforce_for_root`

* The options enforce the following rules:

| Option          | Description                                                 |
|-----------------|-------------------------------------------------------------|
| minlen=10       | Requires a minimum password length of 10 characters.        |
| ucredit=-1      | Requires at least one uppercase character.                  |
| dcredit=-1      | Requires at least one digit.                                |
| lcredit=-1      | Requires at least one lowercase character.                  |
| maxrepeat=3     | Limits consecutive repeated characters.                     |
| reject_username | Rejects password containing the username.                   |
| difok=7         | Requires sufficient differences from the previous password. |
|enforce_for_root | Applies password quality checks to root password changes.   |

🚨 Do not replace the entire PAM configuration line blindly. Preserve the existing option and verify the configuration before testing password changes.

-----------------------------------------------------

<h2> 7️⃣ Connecting via SSH (NAT)</h2>
Once SSH and UFW are configures, the virtual machine can be accessed remotely.
<h3> → Check firewall rules </h3>

`sudo ufo status verbose`
  - This displays the firewall status and the configured rules, including allowed and denied ports.

<h3> → Install network utilities </h3>

`sudo apt install net_tools`
- This package provides classic network utilities, including `netstat`.

<h3> → Check listening network connections </h3>

`sudo netstat -tulpn`
- This displays listening TCP and UDP sockets, along with associated processes when permissions allow.
- Check that the SSH service is listening on port 4242.

<h3> → Check the virtual machine IP address </h3>

`hostname -I`
- This displays the IP addresses assigned to the machine.

<h3> → Connect through SSH </h3>

`ssh <username>@<IP> -p 4242`
- Replace <username> and <IP> with appropriate values.

**NAT configuration note:** When the virtual machine uses NAT networking, the hypervisor may require port forwarding. In that case, the SSH client may need to connect to the host machine's IP address and the forwarded host port instead of the virtual machine's private IP address.

**Note about port68:** Do not block this port without a specific requirement. It is associated with DHCP client traffic, and unnecessary firewall rules can interfere with network configuration.

<h2> 8️⃣ System Monitoring Script</h2>
The Born2BeRoot monitoring script collects information about the virtual machine and displays it periodically.

The script uses system commands and files to retrieve information about hardware, memory, storage, network activity and user activity.

<h3> → System architecture </h3>

`arch=$(name -a)`
* Retrieves general information about the system architecture and kernel.

<h3> → Monitoring metrics </h3>

| Metric | Description |
|-----------------------|



