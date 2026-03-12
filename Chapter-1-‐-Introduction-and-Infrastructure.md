Welcome to the Docker-lab wiki!

# *INTRODUCTION:*

This lab was created using only two small virtual machines and wants demonstrate how Docker could be useful for having different applications coexist on the same host. 
All containers, networks and volumes are declared in docker compose file. 
This is a didactic lab and its use in a production environment is strongly discouraged. 
If you have computational capacity, it would be useful to implement in an HA cluster.


# *THE INFRASTRUCTURE:*

I have used only 2 VM's with the following specifics:
VM-Docker: 
* Debian 12 OS 
* vCPU's 
* 4096 MB RAM
* 20 GB vDisk

VM-NAS
* TrueNas OS 
* 2 vCPU's
* 4096 MB RAM
* 20 GB vDisk (for operating system)
* 2 x 16 GB vDisk (configured as mirror for data pool)
