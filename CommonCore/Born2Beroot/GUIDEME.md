<h1 align="center"> 🐧 Born2BeRoot </h1>
<h1 align="center"> 🖥️ Installation & Configuration Guide </h1>

---

<h2> 1️⃣ Introduction</h2>

This guide documents the installation and configuration process of the Born2BeRoot project, part of the 42 Common Core curriculum.

The goal is to set up a secure Debian-based virtual machine while learning the fundamentals of Linux system administration, user management, SSH configuration, firewall rules, password policies and system monitoring.

The commands in this guide assume that Debian is already installed and that you have access to the root account.

---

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
  
