# 1-iii. ColonialOne

[ColonialOne Wiki](https://colonialone.gwu.edu/)

## ColonialOne Hardware Configuration

The Colonial One High-Performance Cluster currently consists of 213 compute nodes accessible through four login nodes. Login nodes provide remote access through SSH, and file transfer services through SCP/SFTP and Globus. The cluster uses Dell C8000 chassis, with both C8220 (CPU nodes) and C8220x (GPU nodes) models.

The login nodes, which should be used only for submitting jobs, file-transfers, software compilation, and simulation preparation are accessible as login.colonialone.gwu.edu. The two current login nodes can also be directly accessed as login3.colonialone.gwu.edu or login4.colonialone.gwu.edu.
You can use SSH, or SCP/SFTP to connect.

## Available filesystems

There are two main filesystems on Colonial One. The first is connected over NFS and used to store /home and /groups, and has 250TB of usable space. The second is a high-speed Lustre scratch filesystem, accessed as /lustre. There is another filesystem, /import, which can be purchased for archival storage.
By default, you have access to three locations (with a fourth archival option available for purchase):
/home/$netid/ - your home directory. Default quota of 25GB. NOTE no jobs should be run against the /home partition, it is not designed for performance. Use /lustre instead.
/groups/$group/ - shared group space, accessible by anyone in your group. (If you are unsure of what group you are in, the groups command will tell you.) Default quota of 250GB. NOTE no jobs should be run against the /groups partition, it is not designed for performance. Use /lustre instead.
/lustre/groups/$group/ - shared group scratch space
/import/$group/ - archival storage that can be purchased. NOTE no jobs should be run against the /import partition, it is for archival purposes only and is not designed for performance. Use /lustre instead.


To login to ColonialOne, open a terminal window and use ssh to connect:

```
ssh [user]@colonialone.gwu.edu
```

If all goes well, you should see a message indicating that you have logged in.

```
mkdir -p /lustre/groups/nixonlab/$(whoami)/telescope_tutorial
cd /lustre/groups/nixonlab/$(whoami)/telescope_tutorial
```


| [[Previous Section|Unix-Bootcamp]]          | [[This Section|ColonialOne]]  | [[Next Section|ColonialOne]] |
|:-------------------------------------------------------:|:-------------------------------:|:----------------------------:|
| [[Unix Bootcamp|Unix-Bootcamp]] | [[ColonialOne|ColonialOne]] | [[ColonialOne|ColonialOne]]  |