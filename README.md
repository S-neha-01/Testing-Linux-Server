#Practice Assignment: Testing, Linux and Server


#Task 1: System Monitoring Setup


Objective: Configure a monitoring system to ensure the development environment’s health, performance, and capacity planning.

Scenario:
The development server is reporting intermittent performance issues.
New developers need visibility into system resource usage for their tasks.
System metrics must be consistently tracked for effective capacity planning.

Requirements:
Install and configure monitoring tools (htop or nmon) to monitor CPU, memory, and process usage.
Set up disk usage monitoring to track storage availability using df and du.

Implement process monitoring to identify resource-intensive applications.


Steps for Implementation:

Step 1: System Preparation
sudo apt update && sudo apt upgrade -y 
<img width="798" height="260" alt="image" src="https://github.com/user-attachments/assets/9baf0763-a0bc-4842-9a3e-85ac981b2097" />



Step 2: Install System Monitoring Tools :  Install htop

<img width="798" height="388" alt="image" src="https://github.com/user-attachments/assets/a2287add-895a-421f-b148-8f8035c1b407" />



Then htop:
<img width="830" height="460" alt="image" src="https://github.com/user-attachments/assets/f5f925c4-c8d9-4eff-9b47-782b93460cfc" />


Step 3: Setup Disk Usage Monitoring - Use df and du
  Df -h
Check Folder-Level Usage:
sudo du -h --max-depth=1 /var | sort -hr | head -10

<img width="808" height="442" alt="image" src="https://github.com/user-attachments/assets/ad844521-f481-4c07-b6c4-7715360364e0" />



Step 4: Identify Resource-Intensive Processes
ps aux --sort=-%cpu | head -10

<img width="830" height="462" alt="image" src="https://github.com/user-attachments/assets/d8b76d81-5d7b-49a1-97ce-79ecc09c42d4" />


ps aux --sort=-%mem | head -10
<img width="830" height="444" alt="image" src="https://github.com/user-attachments/assets/837a7717-d33e-4bef-9a6e-6e4631b396f1" />

Step 5: Create Basic Reporting Structure
sudo mkdir -p /var/log/system_monitor

<img width="415" height="70" alt="image" src="https://github.com/user-attachments/assets/7dd44ee5-4ca8-4af8-87e4-86bc28561468" />

sudo nano /usr/local/bin/system_monitor.sh
<img width="830" height="458" alt="image" src="https://github.com/user-attachments/assets/3b910c9a-7b1d-4f47-9620-4eef805a781e" />

Step 6: Schedule Monitoring
sudo crontab -e
0 * * * * /usr/local/bin/system_monitor.sh

Step 7: Verify & Review Logs
 ls -lh /var/log/system_monitor/
cat /var/log/system_monitor/monitor_20251105_120000.log



#Task 2 : User Management and Access Control
Objective: Set up user accounts and configure secure access controls for the new developers.

Scenario:
Two new developers, Sarah and Mike, require system access.
Each developer needs an isolated working directory to maintain security and confidentiality.
Security policies must ensure proper password management and access restrictions.

Requirements:
Create user accounts for Sarah and Mike with secure passwords.
Set up dedicated directories: 
Sarah: /home/Sarah/workspace
Mike: /home/mike/workspace
Ensure only the respective users can access their directories using appropriate permissions.
Implement a password policy to enforce expiration and complexity

Steps for Implementation:

Step 1: Create User Accounts - We’ll create two user accounts — Sarah and Mike
sudo adduser Sarah
sudo adduser Mike

<img width="830" height="362" alt="image" src="https://github.com/user-attachments/assets/dcb40da6-3fd1-4306-95fe-4a424b622df2" />


Step 2: Create Isolated Working Directories
sudo mkdir -p /home/Sarah/workspace
sudo chown Sarah:Sarah /home/Sarah/workspace
sudo chmod 700 /home/Sarah/workspace
<img width="415" height="156" alt="image" src="https://github.com/user-attachments/assets/9b561c4d-2053-47a9-9612-845114442b93" />


sudo mkdir -p /home/Mike/workspace
sudo chown Mike:Mike /home/Mike/workspace
sudo chmod 700 /home/Mike/workspace
<img width="415" height="72" alt="image" src="https://github.com/user-attachments/assets/60ab8acb-9434-4867-860d-a94b915d4191" />

Verify Directory Access:
ls -ld /home/Sarah/workspace /home/Mike/workspace


<img width="415" height="135" alt="image" src="https://github.com/user-attachments/assets/d24f5191-af80-4d2e-9b3b-be6c48d1bd80" />


Step 4: Enforce Password Policies
sudo yum install libpwquality -y

<img width="415" height="225" alt="image" src="https://github.com/user-attachments/assets/f78f646c-eed7-4f97-bd5b-139b20d82533" />


Step 5: Configure Password Expiry

sudo chage -M 30 -W 7 -I 10 Sarah
sudo chage -M 30 -W 7 -I 10 Mike
sudo chage -l Sarah

Step 6: Enforce Password Complexity
sudo nano /etc/security/pwquality.conf

Add or update the following lines:

minlen = 8
dcredit = -1
ucredit = -1
lcredit = -1
ocredit = -1


<img width="415" height="225" alt="image" src="https://github.com/user-attachments/assets/6e23249f-9b85-4352-a7cd-80d0617f8dcf" />

<img width="195" height="58" alt="image" src="https://github.com/user-attachments/assets/3476c12c-d90e-4a9b-b261-0c1e62d7c3df" />



Task 3 : Backup Configuration for Web Servers
Objective: Configure automated backups for Sarah’s Apache server and Mike’s Nginx server to ensure data integrity and recovery.

Scenario:
Sarah is responsible for managing an Apache web server.
Mike is responsible for managing a Nginx web server. 
Both servers require regular backups to a secure location for disaster recovery.

Requirements:
Sarah and Mike need to automate backups for their respective web server configurations and document roots: 
Sarah: Backup the Apache configuration (/etc/httpd/) and document root (/var/www/html/).
Mike: Backup the Nginx configuration (/etc/nginx/) and document root (/usr/share/nginx/html/).
Schedule the backups to run every Tuesday at 12:00 AM using cron jobs.
Save the backups as compressed files in /backups/ with filenames including the server name and date (e.g., apache_backup_YYYY-MM-DD.tar.gz).
Verify the backup integrity after each run by listing the contents of the compressed file.

Expected Output:
Cron job configurations for Sarah and Mike.
Backup files are created in the /backups/ directory.:

Steps for Implementation:

Step 1: Create Backup Directory
sudo mkdir -p /backups
sudo chown root:root /backups
sudo chmod 755 /backups
ls -ld /backups

<img width="415" height="245" alt="image" src="https://github.com/user-attachments/assets/a4d7a200-9626-46e8-b052-cf07905b09aa" />


Step 2: Create Backup Scripts
Create the script:
sudo nano /home/sarah/apache_backup.sh

<img width="415" height="158" alt="image" src="https://github.com/user-attachments/assets/0935c47f-00ad-44b7-9a2d-fa57dc05f48c" />

For Mike
sudo nano home/mike/nginx_backup.sh

<img width="336" height="32" alt="image" src="https://github.com/user-attachments/assets/5b18649b-d55b-4507-8530-1eeca778a78d" />

sudo chmod +x /home/mike/nginx_backup.sh

Step 3: Test Backup Scripts Manually
sudo /home/mike/nginx_backup.sh
ls /backups/

<img width="415" height="52" alt="image" src="https://github.com/user-attachments/assets/9846faca-2f90-4d74-9689-7128022e1493" />

Step 4: Schedule Automated Backups with Cron
sudo crontab -u sarah -e
sudo crontab -u mike -e

<img width="415" height="52" alt="image" src="https://github.com/user-attachments/assets/485ccf1c-7a80-42dc-8221-1d540fe2cf7f" />
![Uploading image.png…]()


