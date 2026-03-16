


# *Introduction*

This lab was created using only two small virtual machines and wants demonstrate *how Docker could be useful for having different applications coexist on the same host*. 

All containers, networks and volumes are declared in ``` docker-compose.yml ``` file. 

This is a didactic lab and its use in a production environment is strongly discouraged. 
If you have computational capacity, it would be useful to implement an HA cluster.


# *Infrastructure*
I have used only 2 VM's with the following specifics:

VM-Docker: 
* Debian 12 OS 
* 2 vCPU's 
* 4096 MB RAM
* 20 GB vDisk

VM-NAS
* TrueNas OS 
* 2 vCPU's
* 4096 MB RAM
* 20 GB vDisk (for operating system)
* 2 x 16 GB vDisk (configured as mirror for data pool)


In the diagram below, you can see the logic schema of this lab:

<img width="528" height="454" alt="stackfull drawio (2)" src="https://github.com/user-attachments/assets/87632649-68bf-4338-82ee-5ef9ba963d91" />


