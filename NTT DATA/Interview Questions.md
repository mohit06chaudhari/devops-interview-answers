# Interview Questions : NTT DATA

## Questions

1. A filesystem or disk is 100% full. What is your approach?
2. Disk and memory are both at 100%. What is your approach?
3. Memory is 100% used. How do you troubleshoot it?
4. What do you know about Pacemaker clustering, and how would you troubleshoot a Pacemaker cluster?
5. Explain the RAID levels and which one you would choose.
6. How do you manage Linux services?
7. How does cron work, and how do you troubleshoot a job that did not run?
8. How would you troubleshoot Apache when the website is unavailable?
9. How do you check server load?

## Interview Questions Category wise

### 1. Linux Filesystem and Disk Troubleshooting
1. A filesystem or disk is 100% full. What is your approach?
2. Disk and memory are both at 100%. What is your approach?

### 2. Linux Memory Troubleshooting
3. Memory is 100% used. How do you troubleshoot it?

### 3. High Availability and Clustering
4. What do you know about Pacemaker clustering, and how would you troubleshoot a Pacemaker cluster?

### 4. Storage and RAID
5. Explain the RAID levels and which one you would choose.

### 5. Linux Service Management
6. How do you manage Linux services?

### 6. Scheduling and Automation
7. How does cron work, and how do you troubleshoot a job that did not run?

### 7. Web Server Troubleshooting
8. How would you troubleshoot Apache when the website is unavailable?

### 8. Linux Performance and Monitoring
9. How do you check server load?

# Summary Insight

This NTT DATA round is strongly focused on Linux administration and production troubleshooting, which are part of the broader DevOps and cloud infrastructure profile in the current resume. The interviewer is checking whether the candidate follows a safe, evidence-based sequence rather than jumping directly to restarting services, killing processes or deleting files.

The recurring pattern is: confirm the alert and impact, collect system evidence, identify the actual cause, apply the least-risk corrective action, verify recovery, and document the incident. Be comfortable with filesystem and inode checks, LVM capacity, memory versus cache, systemd services, cron logs, Apache logs, RAID trade-offs and Linux load averages.

Pacemaker, RAID and Apache are not explicitly listed as hands-on responsibilities in the current resume. Explain the concepts and troubleshooting sequence confidently, but do not claim production ownership or cluster administration unless that reflects actual experience.

# Answers

# 1. A filesystem or disk is 100% full. What is your approach?

### Answer

First, I confirm which filesystem is full and whether the alert is for space usage or inode usage. I do not start deleting files immediately because it could be application data, database files or something required by the operating system.

I follow this sequence:

1. **Confirm the affected mount point.**
   - **df -hT** shows filesystem type, mount point and space utilisation.
   - **df -i** checks inode utilisation. A filesystem can report 100% usage because it has run out of inodes even when some disk space remains.
   - **lsblk** helps me understand the disk, partition and mount layout.

2. **Find what is consuming the space.**
   - I use **du -xhd1 /mountpoint** to identify large directories without crossing into other mounted filesystems.
   - I drill into the largest directory and check logs, temporary files, application data, backups and old deployment files.
   - I use **find** to identify unusually large or old files, but I verify ownership and purpose before taking action.

3. **Check for deleted files that are still open.**
   - Sometimes a large log file is deleted, but a running process still holds it open. In that case, **df** may show the space as used while **du** cannot find the file.
   - I check with **lsof +L1** and coordinate a safe log reopen or service restart with the application owner.

4. **Restore capacity safely.**
   - I clean only approved temporary files, rotated logs or old artifacts after confirming retention requirements.
   - If the filesystem is on LVM and more capacity is required, I check the volume group first and then plan an approved logical-volume and filesystem expansion.
   - For XFS, the filesystem is commonly grown with **xfs_growfs**; for ext4, **resize2fs** is used after the underlying block device has been expanded. I first confirm the filesystem type and exact device.

5. **Validate and prevent recurrence.**
   - I rerun **df -hT** and **df -i**, confirm the application is healthy and check that the alert has cleared.
   - I review log rotation, retention, monitoring thresholds and capacity trends so the issue does not repeat.

For example, if **/var** is full because an application log has grown continuously, I identify the owning process and log, check whether log rotation is working, and use the approved cleanup or log-reopen procedure. I would not simply remove an active log file.

### Useful commands

~~~bash
df -hT                         # Check filesystem space and type  # Check disk space.
df -i                           # Check inode usage  # Check disk space.
lsblk -f                        # View disks, partitions and filesystem types  # List disks and partitions.
du -xhd1 /var                   # Find large directories under /var  # Check directory size.
find /var -xdev -type f -size +500M -ls  # List large files on that filesystem  # Find matching files.
lsof +L1                        # Find deleted files still held open  # Explain this line in the example.
pvs                             # Check LVM physical volumes  # Explain this line in the example.
vgs                             # Check volume-group free space  # Explain this line in the example.
lvs                             # Check logical volumes  # Explain this line in the example.
~~~

**Interview point:** Do not say that you will immediately delete files or reboot the server. First identify the full mount point, the actual consumer and the business impact.

---

# 2. Disk and memory are both at 100%. What is your approach?

### Answer

I would treat this as a high-priority resource exhaustion incident because both storage and memory pressure can affect the operating system and application availability.

First, I check whether the server is responding and identify the affected application and business impact. I also check whether the two alerts started at the same time.

**For disk pressure**, I check **df -hT** and **df -i** to identify the affected filesystem and whether the issue is space or inode exhaustion. I then use **du** and **lsof +L1** to identify large directories or deleted files still held open.

**For memory pressure**, I check **free -h**, **top** and **vmstat 1**. I look at available memory, swap usage, swap activity and the processes consuming the most memory. I also check whether the kernel has recorded an out-of-memory event.

Then I correlate the findings. For example, an application could have a memory leak and also be writing excessive logs. That can cause memory pressure and fill the disk around the same time. But I would verify this from process usage, logs and timestamps instead of assuming it.

I take the safest corrective action based on the cause. That may mean cleaning approved temporary data, correcting log growth, expanding storage through the approved LVM process, or coordinating with the application team to address a memory-consuming process. I would not kill a process or restart a database or application without understanding the impact and following the incident/change procedure.

Finally, I validate memory, swap and filesystem usage again, check application health, and monitor the server to confirm that both conditions have stabilised.

### Useful commands

~~~bash
df -hT                         # Check filesystem usage  # Check disk space.
df -i                           # Check inode usage  # Check disk space.
free -h                         # Check RAM and swap summary  # Check memory usage.
top                             # Identify high CPU and memory processes  # View processes and resource usage.
ps aux --sort=-%mem | head      # Show processes using the most memory  # List running processes.
vmstat 1                        # Observe memory, swap and CPU activity  # Check system activity.
swapon --show                   # Check active swap devices  # Explain this line in the example.
journalctl -k                   # Review kernel messages, including OOM events  # Read system or service logs.
~~~

**Interview point:** Linux may use otherwise-idle RAM for cache. Do not assume that 100% memory shown as used automatically means the server is out of usable memory. Check the available memory and swap activity.

---

# 3. Memory is 100% used. How do you troubleshoot it?

### Answer

First, I check whether memory is genuinely exhausted or whether Linux is using memory for cache and buffers. The most important value in the initial check is available memory, not just the used percentage.

I start with **free -h** and review total, used, available and swap memory. Then I use **top** or **ps** to identify which processes are consuming the most memory.

After identifying the process, I investigate why its memory usage is high. It could be normal workload growth, a memory leak, too many worker processes, an incorrect application configuration or an unexpected traffic spike.

I also check **vmstat 1** to see whether the server is continuously swapping, and I review kernel logs for OOM-killer messages. If it is a Java or other application process, I coordinate with the application team to inspect its memory configuration and application-level evidence.

I do not immediately kill the process or clear Linux caches. If a process must be restarted, I follow the service owner and change or incident procedure. After remediation, I verify available memory, swap activity and application health, and continue monitoring.

### Useful commands

~~~bash
free -h                         # Check available RAM and swap  # Check memory usage.
top                             # Identify memory-heavy processes  # View processes and resource usage.
ps aux --sort=-%mem | head      # List processes by memory usage  # List running processes.
vmstat 1                        # Check swap-in and swap-out activity  # Check system activity.
swapon --show                   # Show active swap  # Explain this line in the example.
cat /proc/meminfo               # Inspect detailed memory information  # Explain this line in the example.
slabtop                         # Inspect kernel slab memory usage  # Explain this line in the example.
journalctl -k                   # Look for OOM-killer messages  # Read system or service logs.
~~~

**Interview point:** Linux uses free RAM for filesystem cache to improve performance. That cache can be reclaimed when applications need memory. High used memory alone is not enough to conclude that there is a memory leak; check **MemAvailable** and swap activity.

---

# 4. What do you know about Pacemaker clustering, and how would you troubleshoot a Pacemaker cluster?

### Answer

Pacemaker is a Linux high-availability cluster resource manager. It manages resources such as services, virtual IP addresses and filesystems across cluster nodes. It can monitor those resources and move or recover them when a node or resource fails.

Pacemaker commonly works with Corosync. Corosync handles cluster communication and membership, while Pacemaker decides where resources should run and manages their state. Fencing, also called STONITH, is important because it helps isolate a node that is unresponsive and prevents two nodes from incorrectly accessing the same resource.

I would troubleshoot the cluster in a structured way:

1. **Check overall cluster health.** I use **pcs status --full** to see node states, resource states, failed actions and whether resources are running on the expected node.
2. **Check node communication and quorum.** I check Corosync status and quorum. If the nodes cannot communicate or quorum is lost, the cluster may stop resources to avoid unsafe operation.
3. **Check the failed resource.** I review the resource configuration, monitoring failures, constraints, dependencies and relevant service logs.
4. **Check fencing.** I verify that the fencing device and its configuration are healthy. I would not disable fencing just to force a resource to start because that can create a split-brain or data-corruption risk.
5. **Correct the root cause first.** Once the underlying issue is fixed, I use the approved cluster procedure to clear the failure count or allow the resource to recover. I then verify that the resource is running on the correct node and that the application is accessible.

For example, if a clustered service is stopped after a node failure, I would first confirm node membership, quorum and fencing status. Then I would investigate the resource failure and confirm whether the service can safely run on the remaining node. I would not manually start the same service outside Pacemaker because that could conflict with cluster control.

### Useful commands

~~~bash
pcs status --full               # View detailed Pacemaker cluster status  # Explain this line in the example.
pcs node status                 # Check cluster node status  # Explain this line in the example.
pcs resource status             # Check managed resource status  # Explain this line in the example.
pcs resource config             # Review resource configuration  # Explain this line in the example.
corosync-quorumtool -s          # Check cluster quorum  # Explain this line in the example.
corosync-cfgtool -s             # Check Corosync communication links  # Explain this line in the example.
pcs stonith status              # Check fencing resources  # Explain this line in the example.
journalctl -u pacemaker -u corosync  # Review cluster service logs  # Read system or service logs.
~~~

After the root cause is corrected, a resource failure can be cleared using the appropriate **pcs resource cleanup** command for that resource. I would confirm the correct syntax and follow the cluster runbook for the installed Pacemaker/pcs version before doing so.

**Interview point:** The key terms are Pacemaker, Corosync, quorum, resource agents, constraints and fencing/STONITH. Do not claim that you have administered production Pacemaker clusters unless you have actually done so. The current resume does not list Pacemaker as a hands-on skill.

---

# 5. Explain the RAID levels and which one you would choose.

### Answer

RAID stands for Redundant Array of Independent Disks. It combines multiple physical disks to improve performance, provide fault tolerance, or both. The right RAID level depends on the application's performance, capacity and availability requirements.

- **RAID 0 – Striping:** Data is split across disks. It provides good performance and uses the full combined capacity, but it has no redundancy. If one disk fails, the array fails. I would not choose it where data availability is important.
- **RAID 1 – Mirroring:** The same data is written to two disks. It provides redundancy and is simple to manage, but usable capacity is roughly half of the total raw capacity in a two-disk mirror.
- **RAID 5 – Striping with single parity:** It requires at least three disks and can tolerate one disk failure. It provides better usable capacity than mirroring, but writes have a parity overhead.
- **RAID 6 – Striping with double parity:** It requires at least four disks and can tolerate two disk failures. It is useful when additional disk-failure protection is important, although it has more write overhead than RAID 5.
- **RAID 10 – Mirroring plus striping:** It combines RAID 1 mirrors with RAID 0 striping. It requires at least four disks, offers good read/write performance and can tolerate a disk failure in each mirror pair. Usable capacity is generally around half of the raw capacity.

**My choice would depend on the workload.** For a database or application workload that needs strong performance as well as disk redundancy, I would generally consider RAID 10. For a large storage array where usable capacity and protection against two disk failures are important, I would consider RAID 6. For a simple operating-system mirror, RAID 1 may be sufficient.

Before choosing, I would confirm the I/O pattern, capacity requirement, rebuild risk, controller/software support and recovery requirements.

One important point is that RAID is not a backup. It helps with disk failures, but it does not protect against accidental deletion, corruption, ransomware or site-level failure. Backups are still required.

**Interview point:** Avoid saying one RAID level is always best. Explain the trade-off between performance, usable capacity and fault tolerance.

---

# 6. How do you manage Linux services?

### Answer

On modern Linux distributions, I mainly use **systemd** and the **systemctl** command to manage services.

For example, when an application or system service is reported as unavailable, I first check its status rather than restarting it immediately.

I use **systemctl status** to see whether the service is active, failed or inactive. If it has failed, I check its logs using **journalctl -u servicename** and identify the reason. It could be a configuration issue, missing dependency, permission problem, port conflict or resource issue.

Depending on the requirement, I use **start** to start a service, **stop** to stop it, **restart** to restart it, and **reload** to apply configuration changes without a full restart when the service supports reload.

I use **enable** when a service should start automatically during boot, and **disable** when it should not. If a systemd unit file has been added or modified, I run **systemctl daemon-reload** so systemd reads the updated unit definitions.

After making the change, I verify the service status, listening port and application response. For production services, I follow the approved change process and check the impact before restarting.

### Useful commands

~~~bash
systemctl status sshd            # Check the service status  # Check or manage a Linux service.
systemctl start sshd              # Start the service  # Check or manage a Linux service.
systemctl stop sshd               # Stop the service  # Check or manage a Linux service.
systemctl restart sshd            # Restart the service  # Check or manage a Linux service.
systemctl reload sshd             # Reload configuration if supported  # Check or manage a Linux service.
systemctl enable sshd             # Enable automatic startup at boot  # Check or manage a Linux service.
systemctl disable sshd            # Disable automatic startup at boot  # Check or manage a Linux service.
systemctl list-units --type=service  # List loaded service units  # Check or manage a Linux service.
journalctl -u sshd                # Review service logs  # Read system or service logs.
systemctl daemon-reload            # Reload systemd unit definitions  # Check or manage a Linux service.
~~~

The service name varies by distribution and package. For example, the SSH service is commonly **sshd** on RHEL-family systems and may be **ssh** on Ubuntu.

**Interview point:** **restart** and **reload** are not the same. A restart stops and starts the process; reload asks the service to re-read its configuration without a full restart, if supported.

---

# 7. How does cron work, and how do you troubleshoot a job that did not run?

### Answer

Cron is a Linux job scheduler. It runs commands or scripts automatically at the time and frequency defined in a crontab.

A cron schedule has five time fields: minute, hour, day of the month, month and day of the week, followed by the command.

For example:

~~~cron
# 0 2 * * * /opt/scripts/backup.sh
0 2 * * * /opt/scripts/backup.sh
~~~

This runs the backup script every day at 2:00 AM, based on the system's cron timezone.

If a job does not run, I troubleshoot it step by step:

1. **Check the crontab.** I use **crontab -l** for the current user or **crontab -l -u username** for another user's crontab, subject to permissions. I verify the schedule and command path.
2. **Check the cron service.** On RHEL-family systems, the service is normally **crond**; on Ubuntu, it is normally **cron**.
3. **Check cron logs.** I look in **/var/log/cron** on many RHEL-family systems, **/var/log/syslog** on Ubuntu systems, or the journal, depending on the distribution's logging configuration.
4. **Check the script itself.** I verify that the file exists, has execute permission, uses a valid interpreter and does not depend on an interactive shell.
5. **Check the execution environment.** Cron has a limited environment, so I use absolute paths, define required variables and check file permissions, ownership and access to mounted filesystems.
6. **Check output and errors.** I redirect output to a log file or verify local mail delivery if the system is configured for it. I also check whether the script failed after starting.

For example, a script may work when I run it manually but fail through cron because the PATH is different. Using the full path to the command and logging standard output and errors can help identify that issue.

After fixing the cause, I test the command safely and confirm the next scheduled run. For a job that must run after the server has been powered off, I also check whether the requirement calls for anacron or a systemd timer, because traditional cron does not automatically replay every missed scheduled run.

### Useful commands

~~~bash
crontab -l                       # List the current user's cron jobs  # Explain this line in the example.
crontab -l -u appuser            # List another user's crontab, with permission  # Explain this line in the example.
systemctl status crond           # Check cron service on RHEL-family systems  # Check or manage a Linux service.
systemctl status cron            # Check cron service on Ubuntu systems  # Check or manage a Linux service.
journalctl -u crond              # Review cron service logs where available  # Read system or service logs.
grep CRON /var/log/cron          # Check cron logs on systems using this file  # Search for matching text.
grep CRON /var/log/syslog        # Check cron messages on many Ubuntu systems  # Search for matching text.
ls -l /opt/scripts/backup.sh     # Check script ownership and permissions  # Explain this line in the example.
~~~

**Interview point:** The common causes are an incorrect schedule, cron service stopped, wrong user, missing execute permission, relative paths, a different PATH, environment variables, permissions or script errors.

---

# 8. How would you troubleshoot Apache when the website is unavailable?

### Answer

I would troubleshoot from the server outward and identify whether the issue is with the Apache service, its configuration, the application behind it, or the network path.

First, I confirm the impact. I check whether the website is unavailable for everyone or only from a particular network. I then check the Apache service status. The service is commonly called **httpd** on RHEL-family systems and **apache2** on Ubuntu.

Next, I check the Apache configuration using **apachectl configtest** or the distribution's equivalent. If the configuration is valid, I review the error and access logs to identify the reason for the failure.

I also check whether Apache is listening on the expected port using **ss -lntp**, and test the local endpoint using **curl**. If Apache is running but the website is still unavailable, I check firewall rules, DNS resolution, load-balancer health checks, TLS certificates and the backend application if Apache is acting as a reverse proxy.

I use the HTTP response to narrow down the issue. A 403 may indicate permissions or access restrictions; a 404 may indicate a URL or document-root issue; a 500 points towards an application or server-side error; and a 502 or 503 may indicate that a backend service is unavailable or unhealthy.

After identifying the root cause, I apply the approved correction, reload or restart Apache only when required, and verify the website from both the server and an external client.

### Useful commands

~~~bash
systemctl status httpd             # Check Apache on RHEL-family systems  # Check or manage a Linux service.
systemctl status apache2           # Check Apache on Ubuntu systems  # Check or manage a Linux service.
apachectl configtest               # Validate Apache configuration  # Explain this line in the example.
apachectl -S                       # Review virtual-host configuration  # Explain this line in the example.
ss -lntp                           # Check listening ports and processes  # Explain this line in the example.
curl -I http://localhost           # Test the local HTTP response  # Test the HTTP endpoint.
journalctl -u httpd                 # Review Apache service logs on RHEL  # Read system or service logs.
tail -f /var/log/httpd/error_log   # Follow the Apache error log on RHEL  # Explain this line in the example.
tail -f /var/log/apache2/error.log # Follow the Apache error log on Ubuntu  # Explain this line in the example.
~~~

Log locations and service names vary by distribution and configuration. I would confirm the configured paths before assuming the default location.

**Interview point:** Do not stop at “Apache is running.” A running web-server process does not prove that the website, virtual host, TLS endpoint or backend application is healthy.

---

# 9. How do you check server load?

### Answer

I check server load using commands such as **uptime**, **top**, **w** and **vmstat**. I also use **mpstat**, **iostat** and **sar** when I need more detail, depending on which monitoring utilities are installed.

I usually start with **uptime** because it shows the load average for the last 1, 5 and 15 minutes. I compare those values with the number of CPU cores. Load average is not the same as CPU utilisation; on Linux, it represents tasks that are runnable or waiting in uninterruptible state, which can include I/O waits.

Then I use **top** to identify whether the load is related to CPU, memory or process activity. If I suspect disk I/O, I use **iostat** to check device utilisation and wait behaviour. If I suspect memory pressure, I use **free -h** and **vmstat**.

For example, if a server has four CPU cores and its load average remains around eight, I investigate further because the number of runnable or uninterruptible tasks is higher than the available CPU count. I then check whether the processes are consuming CPU or waiting for disk I/O. I do not conclude that the CPU is 200% utilised just from that load-average value.

Finally, I correlate the server-level results with monitoring dashboards and application response times to understand the actual impact.

### Useful commands

~~~bash
uptime                           # Check 1, 5 and 15 minute load averages  # Check system uptime and load.
top                              # Check CPU, memory and process activity  # View processes and resource usage.
w                                # View logged-in users and system load  # Explain this line in the example.
nproc                            # Check the number of available CPU cores  # Explain this line in the example.
vmstat 1                         # Observe CPU, memory and blocked processes  # Check system activity.
mpstat -P ALL 1                  # Check utilisation for each CPU  # Explain this line in the example.
iostat -xz 1                     # Check disk I/O performance  # Check disk input and output.
free -h                          # Check memory and swap  # Check memory usage.
sar -q 1 5                       # Collect load and run-queue statistics  # Explain this line in the example.
~~~

**Interview point:** Always compare load average with the number of CPU cores and inspect whether processes are waiting for CPU or I/O. Load average alone does not identify the root cause.

---

# Accuracy Notes

- The current resume identifies the candidate as a DevOps and Cloud Infrastructure Engineer with 5+ years of experience at TCS. It supports enterprise Linux operations including filesystems, permissions, packages, patching and LVM, along with Bash/Python automation, cron/crontab, Nagios monitoring and production incident/change support.
- Pacemaker, Corosync, RAID administration and Apache administration are not explicitly listed as hands-on responsibilities in the current resume. The answers explain standard Linux concepts and troubleshooting approaches; describe them as practical experience only if they match work actually performed.
- Commands and log paths can vary between RHEL, SUSE, Ubuntu and software versions. Confirm the distribution, service name, filesystem type and cluster version before executing a command.
- Any cleanup, process termination, service restart, filesystem expansion or cluster recovery in production must follow the organisation's approval, backup and change-control procedures.


## Resume Alignment

The candidate profile is aligned exclusively to the current source-of-truth resume, **DevOps_SRE_Engineer_Mohit_Chaudhari(7).pdf**: **DevOps Engineer** with 5+ years of experience; TCS (April 2021–Present) as an AWS Dev Operations Engineer in Cloud Infrastructure Operations; Pune, India; serving notice period with one month remaining; B.E. Mechanical Engineering, University of Mumbai, 2019; AWS Certified Solutions Architect – Associate (SAA-C03) exam cleared on 21 November 2026, RHCSA and Microsoft Azure Fundamentals. The resume supports AWS infrastructure operations, Terraform, CloudFormation, Ansible, Jenkins, GitLab CI/CD, Git/GitHub/GitHub Actions, Docker, Kubernetes (EKS, GKE, Minikube), Helm, monitoring, Python and Bash. Linux administration is a supporting skill, not the candidate’s primary job title. GCP is listed in the skills section, but the resume does not state GCP-only years or give detailed GCP project responsibilities. The resume does not name a client or a specific project. Do not claim tools, implementation details, project metrics or ownership that the resume does not support. Preserve each interviewer question exactly as provided.
