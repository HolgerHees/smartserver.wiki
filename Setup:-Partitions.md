## Recommendation for hard disk partitioning

Based on the [recommended hardware setup](http://www.intranet-of-things.com/smarthome/infrastructure/server/) the system has two logical hard drives. 

The first one is the ssd, which is used for the boot, system, data and swap partition.

The second one, which is a logical raid 1 with two physical hard disks, is used for the user data.

The whole setup looks like

disk    |  path       |  fs type    |  size       | info
:------:|:-----------:|:-----------:|:-----------:|:-----------:
SSD     | /boot/efi    | vfat       | 500MB       | EFI boot partition
SSD     | /            | ext4       | 30GB        | system partition
SSD     | /dataDisk    | ext4       | 200GB       | data partition (for e.g. ftp, htdocs, openhab, tmp, var and custom etc)
SSD     | swap         | swap       | 8GB         | swap
RAID1   | /dataRaid    | ext4       | 3TB         | user data (e.g. nextcloud, backups incl. rsync of /dataDisk) 
