An overview of the working of Nephos has been explained. The code for the same has been documented appropriately and developers can use this as a reference for understanding it better.

## Starting Nephos
Once Nephos is installed into the system, it can be started `nephos start` or `python3 -m nephos start` depending on the method of installation.<br/><br/>
To get information about the module version and author, `nephos version` or `python3 -m nephos version`.<br/> The command displays the following information:
- __title__ <br/>
- __description__ <br/>
- __author__ <br/>
- __author_mail__ <br/>
- __license__ <br/>
- __version__ <br/>
- __release__ <br/>



**NOTE**<br/>
Only a single instance of Nephos can be run at a time, this is done by using a [PID file and locking](https://stackoverflow.com/questions/380870/python-single-instance-of-program) onto it when the code is running. This is done in order to avoid multiple errors but the major one is having two schedulers running at the same time. Two schedulers at the same time can mess up with the recording and also cause malfunctioning of preprocessing and uploading modules.