Welcome to the Nephos wiki!

Here you can find all the information required to setup, configuration and running of Nephos on your system.
***
## Abstract
Project Nephos aims at simplifying the process of moving samples from local storage to cloud for Universities by automating, almost, all the steps involved. It will be consisting of three independent modules; a recording module, processing module, and uploading module.

The recording module will be responsible for managing the addition of channel lists, set up of recording jobs and saving the recorded streams. The processing module will parse saved samples, associate tags, extract subtitles and convert the video files to MP4 to reduce the file size. The uploading module will upload the processed stream files, and also share the sample with other universities if required.

Nephos will be developed, using Python and few other open source projects, to accomplish all the above-mentioned tasks with cent-percent reliability and zero failures (unless wrong data is input, which will get logged). Testing and logging will be an integral part of the Nephos development and running cycle, respectively.
***
## Installation (And Setup)
1.  [Install Python3](https://kerneltalks.com/tools/install-python-3-on-linux-redhat-centos-ubuntu/)
2. [Install Pip](https://www.tecmint.com/install-pip-in-linux/)
### Install Using PyPI package
#### NOTE: This method is compromised at the moment!
3.1 Install Nephos<br/>
  `pip install nephos`<br/>
3.2 Check if the install was successful<br/>
  `nephos version`<br/>
4. Run Nephos<br/>
  `nephos start`
### Install Using Git Clone
3.1 Clone the repository<br/>
  `git clone https://github.com/thealphadollar/Nephos.git && cd Nephos`<br/>
3.2 Install Pipenv<br/>
  `pip install pipenv`<br/>
3.3 Install nephos' requirements (this step also creates a virtual environment to run nephos)<br/>
  `pipenv install`<br/>
4 Run Nephos<br/>
  `python3 -m nephos start`
## How it works?
## Running
## Editing Configuration
## Adding Channels
## Adding Jobs
## Appending Entities To The Sharing List
## Reporting Bugs
***
# **This wiki is a work in progress!**

