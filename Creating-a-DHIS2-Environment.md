This document will describe how to get DHIS2 running on your machine using docker. If you don't have docker, [follow these instructions](https://docs.docker.com/engine/installation/) and install it on your machine first.

We're going to follow the instructions listed here:

https://github.com/pgracio/dhis2-docker

Although there are of course some gotchas which I'll explain.

# Step 1: Install docker-compose
Use this link: https://docs.docker.com/compose/install/
to install docker-compose (if you're on linux). Make sure you get the most recent version of docker-compose (1.9) otherwise you will run into issues. It is for this reason you CANNOT use apt-get, the version will be too out of date. Luckily its just 2 commands: curl and chmod. Login as root (sudo su) before running them and you should have no issues.

# Step 2: Existing Postgres issues
The docker compose command we're going to run is going to spin up a new instance of postgres on port 5432, which means you will have conflicts with your existing postgres if its running on port 5432. Before you kill your postgres, it might be a good idea for you to just switch the port you're running on right now. Run this query on a database in your postgres: `SHOW config_file;`. Cd to this directory, then modify postgresql.conf and change the port (I used 5442). Now its easiest to reboot your computer, or if you want to go crazy you can figure out all the manual commands to reboot postgres using pg_ctl and `SHOW data_directory`.

# Step 3: Run docker-compose
Run these commands:

`git clone git://github.com/pgracio/dhis2-docker.git`

`cd dhis2-docker`

`docker-compose up`

in a terminal. If you want to run it in the background you can add the -d flag, and then check the logs with `docker logs dhis2-web` or `docker logs dhis2-database`.

# Step 4: Hit the webapp
http://127.0.0.1:8085

and connect using username admin and password district