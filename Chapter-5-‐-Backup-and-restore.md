Having backups in an operating environment is essential, but backups is useless if the restore is not tested, so I decided to dedicate a section related to the restore instructions. In this case, we add a security level because we have also a cloud backup. as show below:

<img width="578" height="339" alt="backupschema drawio (1)" src="https://github.com/user-attachments/assets/0c75aae0-22fd-498f-99f9-b69d67882938" />



# *Backup script explaination*

On the Docker machine, run the backup.sh script (shown below), which goes to backup to a Truenas VM.

The Truenas VM has a minimal setup with 2 16gb disks in mirror config and only one pool.

The script backus up CRM DB and docker-compose.yml file. I should also to backup the entire "config" directory of the project

The directories on the NAS where backups are performed are: 
mnt/pool1/backup/db
mnt/pool1/backup/docker

I also created a user called backupuser for backups.

The script transfers data via rsync, so it is essential that you generate SSH keys on the Docker VM and copy the public key to the nas with the command: ssh-copy-id backupuser@IP_TRUENAS

The script works as follows:
Enter in the database container and dump espocrm DB
Back up docker compose files
Transfers them to the NAS via rsync
Cleans up local copies

N.B: be sure that backup user has R&W permission in destination folder

# *Config Google Drive backups*

<img width="781" height="371" alt="Screenshot 2026-03-11 155639" src="https://github.com/user-attachments/assets/f2782990-9847-4547-974e-9bf8fcfad88a" />

If you enter in Truenas web interface and navigate to "Data Protection", you can add a cloud sync task.
I choose Google Drive to test this feature because it offers Google authentication, that's really easy and fast.

You can easily config the task as shown below:

<img width="781" height="401" alt="Screenshot 2026-03-11 155425" src="https://github.com/user-attachments/assets/a878c586-04e6-4086-8b65-f297b08db39e" />

# *Restore*

I thik that showing the restore procedure to  the customers grants you an high reliability level.

In this case, the procedure of restore is the following:

