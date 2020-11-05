# Migration
## Back-up Database
Before the migration, it is needed to make sure you copy the backup file & openrc.sh file. The files are located at the following directory:
`/home/ubuntu/docker_compose`

The names of the files that are needed for the migration are the following:
* backup.sh
* openrc.sh

The backup.sh is making sure that the back-up is being made for the database.
The openrc.sh is making sure that the back-up is being sent to the cloud.

To set the cronjob for the file you need to take the following steps:

1. Edit the crontab file for the logged-in user
`crontab -e`
> If you are using crontab for the first time choose your preferred editor
2.  Add the following line to the file:
 `0 */12 * * * /home/ubuntu/docker_compose/backup.sh`
3. Check if it is saved correctly with `crontab -l` 

### Read more
If you wanna know more about the crontab time specification you can find more here:
[https://crontab.guru/](https://crontab.guru/)