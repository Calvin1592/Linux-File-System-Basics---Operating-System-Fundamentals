# Linux-File-System-Basics---Operating-System-Fundamentals

In this lab, I explored the Linux filesystem and gained hands-on experience with the Filesystem Hierarchy Standard (FHS). I navigated the root directory using cd / and examined its structure with commands like ls -l and tree, which helped me understand how Linux organizes files and directories.

I learned to distinguish between directories and symbolic links by analyzing file types and permissions. For example, I observed that directories such as /boot, /etc, and /home are marked with a d, while symbolic links like /bin and /lib are marked with an l. I also reinforced my understanding of Linux permissions (rwx) and how they apply to users, groups, and others.

I explored key directories within the filesystem, including:

/home for user directories

/etc for system configuration files

/var/log for system logs

/usr for binaries, libraries, and shared resources

/dev for device files

/proc for process-related information

I used commands such as tree, ls, and sudo to inspect restricted directories and better understand system structure. I also created a new user (michael) using adduser and verified how home directories are generated and managed.

Additionally, I examined system logs in /var/log, including syslog, auth.log, and dmesg, and used tools like tail -f to monitor logs in real time. I learned how to interpret login records using last and who.

To understand storage, I used commands like fdisk -l, df -h, and lsblk to analyze disk devices, partitions, and filesystem usage. I also explored mount points such as /mnt and /media.

Finally, I reviewed system-level directories like /boot and /root, and examined running processes through /proc alongside the ps -e command.

This lab strengthened my understanding of Linux filesystem structure, permissions, system logs, user management, and essential administrative commands.

[Watch the Video] https://1drv.ms/v/c/4B0F9ECAC205FAB0/IQA9zZvnoNsfTaOcagqatdBfAZc_HpdU2zGbDOhkEqgtKUY?e=7FHvqL
