# Session Takeaways

## Week 1 – Session A
- Learned the basics of IT infrastructure.
- Learned about virtualization and VirtualBox.
- Understood the purpose of virtual machines.

## Week 1 – Session B
- Learned about Windows Server.
- Learned basic networking concepts.
- Practiced working with IP addresses and DNS.
- Learned about Linux Server administration.

## Week 2 - Session A

-## Week 2 – Session A

### CIS Controls Mapping
- **Control 1 – Inventory and Control of Enterprise Assets**
- **Control 2 – Inventory and Control of Software Assets**
- **Control 4 – Secure Configuration of Enterprise Assets and Software**

- ### Topics Covered
- Learned the fundamentals of Windows Server administration.
- Explored basic networking concepts and configurations.
- Practiced working with IP addressing and DNS.
- Learned the fundamentals of Linux Server administration.
- Understood the role of servers in IT infrastructure.

### CIS Controls Mapping
- **Control 4 – Secure Configuration of Enterprise Assets and Software**
- **Control 5 – Account Management**
- **Control 6 – Access Control Management**
- **Control 8 – Audit Log Management**
- **Control 12 – Network Infrastructure Management**

---

# Week 2 – Session B: Practical Work Summary

## 1. Project Setup

- Created a homework directory named `week2-session-b-homework`.
- Created an `evidence` folder to store security check results.
- Prepared the project files for submission.

## 2. Linux Security Checks

- Checked the Ubuntu operating system and kernel information.
- Ran `sudo ufw status verbose` to check the firewall status.
- Checked SSH server configuration using `sshd -T`.
- Reviewed password authentication and root login settings.
- Checked system updates and security-related services.

## 3. Risk Register Creation

- Created a CSV file named `risk-register.csv`.
- Added identified security findings, including firewall and SSH configuration.
- Recorded the CIS control categories, test results, risk resolution directions, and evidence file references.

## 4. SSH Key Generation and GitHub Setup

- Generated an ED25519 SSH key pair using `ssh-keygen`.
- Created a public key (`id_ed25519.pub`) and a private key (`id_ed25519`).
- Added the public key to GitHub under SSH and GPG keys.
- Tested the SSH connection to GitHub.
- Configured SSH to use port 443 because port 22 was unavailable.

## 5. Git Version Control

- Connected the local homework project to a GitHub repository.
- Used `git add` to stage the project files.
- Used `git commit` to save the changes.
- Used `git pull --rebase` to synchronize the local repository with GitHub.
- Used `git push` to upload the project files to GitHub.

## 6. VirtualBox Security Configuration

- Checked the virtual machine network configuration.
- Used NAT networking mode.
- Kept Shared Clipboard disabled.
- Confirmed that no shared folders were configured.

## Conclusion

Completed practical Linux security checks, created a risk register, generated and configured SSH authentication, and used Git commands to upload the homework project to GitHub. Also reviewed the virtual machine security settings to reduce unnecessary exposure.

