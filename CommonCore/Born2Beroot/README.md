<h1 align="center"> 🐧Born2BeRoot </h1>
<p align="center"> A 42 Common Core project focused on Linux system administration, server configuration and security fundamentals through the setup of a virtual machine running Debian. </p>

---

<h2>🎯 Project Objective</h2>
The goal of Born2BeRoot is to configure and manage a secure Linux server within a virtual machine, following a set of strict system administration and security requirements.

This project provides hands-on experience with Linux environments, user management, access control, firewall configuration, SSH services, password policies and system monitoring.

<h3>Key Objectives</h3>

* Set up and manage a Debian virtual machine.
* Configure secure user accounts and group permissions.
* Set up SSH for secure remote access.
* Configure a firewall using UFW.
* Manage sudo privileges and command logging.
* Monitor system resources and server activity.
* Automate periodic system reports using cron.

---

<h2>🖥️ System Administration & Security</h2>
Born2BeRoot covers several essential aspects of Linux server administration and security.

<h3>👥 User and Group Management</h3>

* Create and manage user accounts and groups.
* Assign users to the appropriate groups.
* Configure administrative privileges through sudo.
* Manage access control and user permissions.

<h3>🔐 SSH Configuration</h3>

* Install and configure the OpenSSH server.
* Change the default SSH port to 4242.
* Disable direct root login.
* Configure secure remote access.
* Manage and verify the SSH service.

<h3>🔑 Sudo Security Policies</h3>

* Configure sudo authentication requirements.
* Limit password attempts.
* Customise authentication error messages.
* Enable command input and output logging.
* Define a restricted and secure execution environment.

<h3>🔒 Password Policy Configuration </h3>

* Define password expiration and warning periods.
* Enforce minimum password length.
* Require uppercase, lowercase and numeric characters.
* Restrict repeated characters.
* Prevent the use of username in passwords.
* Apply password security rules through PAM.

---

<h2>📊 System Monitoring Script</h2>
A Bash script designed to collect and display essential system information periodically, providing an overview of the virtual machine's status, activity and resource usage.

<h3>📈 Monitoring Metrics</h3>

| Metric  | Description                                            |
|---------|--------------------------------------------------------|
| arch    | Displays system architecture and kernel information.   |
| cpuf    | Counts the number of physical CPUs.                    |
| cpuv    | Counts the number of virtual CPUs.                     |
| RAM     | Displays memory usage and available RAM.               |
| DISK    | Reports disk usage and storage information.            |
| CPUL    | Displays current CPU utilization.                      |
| lb      | Shows the last system boot date and time.              |
| lvmu    | Checks whether Logical Volume Manager (LVM) is in use. |
| tcpc    | Counts established TCP connections.                    |
| ulog    | Counts currently logged-in users.                      |
| IP and MAC| Displays network IP and MAC agrees information.      |
|cmd      | Counts commands executed through sudo.                 |
|wall     | broadcasts system monitoring information to logged-in users. |

---

<h2>⏱️ Automation with Cron </h2>
Cron is used to automate the execution of the monitoring script at regular intervals.

The monitoring script is configured to run every 10 minutes as a scheduled background task, automatically displaying system information without requiring manual execution.

This automation helps maintain continuous visibility over system activity and resource usage.

---

<h2> 🛠️ Technologies & Tools </h2>

<p align="left">
  <img src="https://img.shields.io/badge/Debian-A81D33?style=for-the-badge&logo=debian&logoColor=white" alt="Debian" />
  <img src="https://img.shields.io/badge/Linux-FCC624?style=for-the-badge&logo=linux&logoColor=black" alt="Linux" />
  <img src="https://img.shields.io/badge/Bash-121011?style=for-the-badge&logo=gnubash&logoColor=white" alt="Bash" />
  <img src="https://img.shields.io/badge/SSH-222222?style=for-the-badge" alt="SSH" />
  <img src="https://img.shields.io/badge/UFW-Firewall-333333?style=for-the-badge" alt="UFW Firewall" />
  <img src="https://img.shields.io/badge/Cron-Automation-333333?style=for-the-badge" alt="Cron" />
</p>

---

<h2>🧠 Skills Developed</h2>

* Linux system administration
* Virtual machine configuration and management
* User, group and permission management
* SSH and secure remote access
* Firewall configuration and network security
* Sudo policies and privilege management
* PAM authentication and password security
* Bash scripting and system monitoring
* Process management and service configuration
* Cron jobs and task automation
* System resource monitoring
* Security hardening and server administration

---

<h2>💡 Key Takeaways</h2>

Born2beroot provided practical experience in configuring and maintaining a Linux server while applying fundamental security principles.

The project strengthened my understanding of system administration, user permissions, network security, service configuration and automation, while highlighting the importance of monitoring and maintaining a secure operating environment.
