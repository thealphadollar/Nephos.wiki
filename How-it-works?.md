An overview of the working of Nephos has been explained. The code for the same has been documented appropriately and developers can use this as a reference for understanding it better.

## Starting Nephos
Once Nephos is installed into the system, it can be started `nephos start` or `python3 -m nephos start` depending on the method of installation.<br/><br/>
To get information about the module version and author, `nephos version` or `python3 -m nephos version`. The command displays the following information:
- __title__ <br/>
- __description__ <br/>
- __author__ <br/>
- __author_mail__ <br/>
- __license__ <br/>
- __version__ <br/>
- __release__ <br/>

As soon as Nephos is started, a check for another instance of the same is done and if another running nephos is identified, the program quits (details at the end). If this is the only running Nephos, the logger is configured using the configuration file (see the configuration page). Moving on, database, scheduler, and maintenance module are initialized. 

### First Run
If it is the first time that Nephos has been run on the system, the client creates create the directory Nephos and it's following subdirectories in user's home directory.
- config: contains user-editable configuration files
- logs: store log information in text
- databases: stores the database for Nephos
- recordings: stores the recorded streams
- processed: stores processed mp4 files and associated files in directories to be uploaded<br/>

### Database Initialisation
If Nephos has been run the first time, by default two database files are created to store channels and share lists, and jobs respectively. The below storage paths can be changed, to some extent, but it is advisable to follow the default config.
- Channel and share lists (default): `$HOME/nephos/databases/storage.db`
- Jobs (default): `$HOME/nephos/databases/jobs.db`<br/>

Two tables are created for Channels and Share entities in `storage.db`. Channels are indexed using their IP address and share lists are indexed using email addresses. Following are the columns available in these tables, the details about them are provided in adding data section.<br/>

##### Channels
- channel_id 
- name 
- ip
- country_code 
- lang
- timezone
- status
##### Share lists
- share_id,
- email
- channel_name 
- country_code
- lang 
- timezone<br/>

Except at the first run of Nephos, database operations remain inactive unless invoked by the runtime commands. 

**NOTE**<br/>
Only a single instance of Nephos can be run at a time, this is done by using a [PID file and locking](https://stackoverflow.com/questions/380870/python-single-instance-of-program) onto it when the code is running. This is done in order to avoid multiple errors but the major one is having two schedulers running at the same time. Two schedulers at the same time can mess up with the recording and also cause malfunctioning of preprocessing and uploading modules.