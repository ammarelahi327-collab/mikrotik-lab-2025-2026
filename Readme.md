##### **Mikrotik CHR Practical Exercise**



##### **Overview**

This repository contains my practical exercise for the Network Support Engineer interview.

The task includes Mikrotik CHR setup, firewall configuration, RADIUS setup using Ansible, and Hotspot configuration.



##### **Steps Performed**



**Step 1: Mikrotik CHR Setup**

* Installed VirtualBox
* Imported Mikrotik CHR image
* Verified CHR is accessible via Winbox



**Step 2: Firewall Configuration**

*  Connected to CHR using Winbox
*  Created firewall rule to block TCP port 443 traffic to 1.1.1.1
*  Screenshot saved as Firewall.pngs



**Step 3: RADIUS Configuration Using Ansible**

* Installed Ansible on Ubuntu
* Created Ansible inventory file (hosts) using nano
* Added Mikrotik CHR connection details in the hosts file
* Created RADIUS.yml Ansible playbook
* Configured RADIUS client with hotspot service
* Executed the playbook successfully
* Verified RADIUS client configuration via Winbox



**Step 4: Screenshots**

*  Captured Ansible output (Ansible.png)
*  Captured RADIUS client configuration (RADIUS.png)



**Step 5: Hotspot Setup**

* Added second network interface in VirtualBox
* Configured Hotspot on ether2
* Exported Mikrotik configuration as chr.rsc



**Step 6: Challenges**

* Ansible connection configuration for Mikrotik



**Step 7:References**

*  Mikrotik Official Documentation
*  Ansible Documentation
*  Online tutorials
*  AI-assisted guidance ChatGPT for understanding and documentation



**Conclusion**

* This task helped me gain hands-on experience with Mikrotik CHR, firewall rules, RADIUS integration, and Ansible                          automation.
