# HDHomeRun DVR Docker Image Build Instructions

## Summary
This documentation has instructions to manually build the image instead of downloading it from Docker Hub.

## Prerequisites
It is assumed you already have Docker and Git installed on your system.  If you need help installing them, see links for documentation on the appropriate sites.
* https://docs.docker.com/
* https://git-scm.com/downloads

Instructions assume you're running Docker on Linux or Linux Virtual Machine.  I know it's possible to run Docker on Mac or Windows using the tools within the Docker Toolbox, but I don't have experience with it.

## Build Instructions
1. Create a directory to put all the files.  

    * I'll refer to this directory as REPO_HOME in this documentation
    * `mkdir REPO_HOME`
2. `cd to REPO_HOME`

3. Clone my repo

    * `git clone https://github.com/arjones67/hdhomerun_dvr.git`

4. `cd REPO_HOME/hdhomerun_dvr`
5. Optional: Modify my config files if you want to change anything.
6. Build the docker image.

    * `docker build -t <whatever you want to call your image> .`
    * Make sure you are in REPO_HOME/hdhomerun_dvr
    * Note as part of this step the newest version of the record engine will be downloaded.
7. Start your image! 

    * `docker run -d --net=host <image name you gave in step 6>`
    * See the repo's README or Docker Hub for additional config arguments that can be passed via the command line.
