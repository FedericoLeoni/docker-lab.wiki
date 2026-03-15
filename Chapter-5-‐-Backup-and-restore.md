Having backups in an operating environment is essential, but backups is useless if the restore is not tested, so I've decided to demonstrate the restore test. 

As shown below, we have also a cloud backup in this environment:

<img width="578" height="339" alt="backupschema drawio (1)" src="https://github.com/user-attachments/assets/0c75aae0-22fd-498f-99f9-b69d67882938" />



# *Backup script explaination*

In the ```backup``` repository there is the backup script, which goes to backup local files to a Truenas VM.

The Truenas VM has a minimal setup with 2 16 GB disks in mirror config and only one pool.

The script backs up EspoCRM database and ``` docker-compose.yml ``` file. I should also to backup the entire ``` config ``` directory of the project

The directories on the NAS where backups are performed are: 

```bash 
mnt/pool1/backup/db
mnt/pool1/backup/docker 
```

I also created a user called ``` backupuser ``` for backups.

The script transfers data via ```rsync```, so is essential that you _generate SSH keys on the Docker VM_ and copy the public key to the NAS with the command: ``` ssh-copy-id backupuser@IP_TRUENAS ```

The script works as follows:
* Enter in the database container and dump espocrm DB
* Back up docker compose files
* Transfers them to the NAS via ```rsync```
* Cleans up local copies

**N.B: be sure that backup user has R&W permission in destination folder**

# *Config Google Drive backups*

<img width="781" height="371" alt="Screenshot 2026-03-11 155639" src="https://github.com/user-attachments/assets/f2782990-9847-4547-974e-9bf8fcfad88a" />


If you enter in the Truenas web interface and navigate to ``` Data Protection ```, you can add a **cloud sync task**.
I choose Google Drive to test this feature because it offers Google authentication, that's really easy and fast.

You can easily config the task as shown below:

<img width="781" height="401" alt="Screenshot 2026-03-11 155425" src="https://github.com/user-attachments/assets/a878c586-04e6-4086-8b65-f297b08db39e" />

# *Restore*

I thik that showing the restore procedure to  the customers grants you an high reliability level.

For this I want to show the EspoCRM database restore procedure:

* ### Step 1: Enter into container and drop database

Enter in the crm-db container and connect to MySQL:

```bash
docker exec -it crm-db bash
mysql -u root -pxxxxx
```

Drop the EspoCRM database:

```SQL
DROP DATABASE espocrm;
EXIT;
```

* ### Step 2: Retrieve the latest backup

At this point the database no longer exists.
If you try to access the CRM via the web interface, you will receive an internal error:

<img width="1916" height="88" alt="Screenshot 2026-03-15 111349" src="https://github.com/user-attachments/assets/604f7a34-8ea1-45ab-8c49-be29a331ca46" />

Exit from container and copy the latest ```.sql``` backup from Truenas using ```rsync```:
```rsync -avz backupuser@192.168.1.186:/mnt/pool1/backup/db/db_last_bck.sql /root/docker-lab/backup```.


* ### Step 3: Recreate the database and restore the backup

Enter in crm-db container again and reconnect to MySQL using the commands shown above.

At this point, recreate the database:

```SQL
CREATE DATABASE espocrm;
EXIT;
```

Exit from container, return in the directory where you've the backup file and run the restore command:

```bash
cat db_backup.sql | docker exec -i crm-db mysql -u root -prootpass espocrm
```

If you access to EspoCRM via web interface again and see all data, the restore has success. 


<img width="919" height="145" alt="Screenshot 2026-03-15 114641" src="https://github.com/user-attachments/assets/9c7f0b28-98da-44e0-b252-7564b57f7e78" />


If you try to enter into database from crm-db container, you see all records restored (in this case i have run a query that shows the meeting created via webpage).

``` SQL
SELECT *
FROM meeting
WHERE name = 'test';
```

<img width="956" height="211" alt="Screenshot 2026-03-15 115102" src="https://github.com/user-attachments/assets/259e7dda-6c4d-437a-812a-0e699b77a984" />







