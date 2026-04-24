# devops-linux-audit
DevOps Linux Audit &amp; User Management
# DevOps Linux Audit & User Management

## Description
This project demonstrates Linux system audit and user management tasks performed during DevOps Lab Exam (Even Sem 2026).

## Commands Used

### Check current user
whoami

### Check logged in users
who
w

### Login history
last

### System info
uname -a
hostname
uptime

### Create groups
sudo groupadd developers
sudo groupadd qa

### Create users
sudo useradd -m -g developers aman
sudo useradd -m -g developers ritu
sudo useradd -m -g qa karan

### Verify users
id aman
id karan

### Delete user ritu
sudo pkill -u ritu
sudo userdel -r ritu

### Verify deletion
id ritu

## Output
(Add screenshots here)

## Conclusion
All tasks were completed successfully.<img width="1536" height="1024" alt="terminal" src="https://github.com/user-attachments/assets/ed3e4243-95c6-449f-bfbd-3b5f2889a9e0" />
