# Documentation and Installation:

## Prerequesites:

Install python >= 3.7.5

    sudo apt install python3.7

## Installation:

Run install script

    sudo ./install.sh

:warning: Note: if Secure Boot is enabled on your system sysdig might not be added to trusted software yet, reinstalling it from packages comes with an automated handler for that (see: [Link to official sysdig installation docs](https://github.com/draios/sysdig/wiki/How-to-Install-Sysdig-for-Linux) )


Install python requirements

    python3.7 -m pip install -r requirements.txt
    python3.7 -m pip install -e .

Build images (per scenario)

    sudo ./buildimages

## Start recording:

argv: 1=warmuptime 2=recordingtime 3=isexploit 4=fullchain
example: 

    sudo $(which python3.7) main.py 5 30 0 0
    
starts recording with:
* 5sec warmup time
* 30sec recording time
* 0 not using exploit
* 0 not using "realistic" attacker mode

## Extra
stop:
docker

    sudo docker stop $(sudo docker ps -aq)

    sudo docker stop $(sudo docker ps -a -q) && sudo docker rm $(sudo docker ps -a -q)

    sudo docker network prune