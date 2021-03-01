This site describes how to deploy prankweb using Docker Compose.

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)
* [Install Docker Compose](https://docs.docker.com/compose/install/)

## Install with host data persistance and conservation
Use this to create an instance that:
* Can use conservation.
* Persists data into ```/data/prankweb``` directory.

Steps:
* Create ```/data/prankweb```.
* Create ```/opt/prankweb``` and navigate into this directory. 
* Clone git repository ```git clone https://github.com/cusbg/prankweb.git .```
* Set environment varaiables ```UID``` and ```GID``` to specify user that should be used by prankweb. Alternatively you can modify the ```docker-compose-develop.yml``` file.
* [OPTIONAL] [prepare conservation](./P2Rank-Deploy-Docker#prepare-conservation).
* Run docker compose ```docker-compose -f docker-compose-develop.yml up -d```
* Now you should see prankweb website at ```http://localhost:8020```

## Install
In this case the data are stored using Docker named volume, conservation is not available.

Steps:
* Create ```/opt/prankweb``` and navigate into this directory. 
* Clone git repository ```git clone https://github.com/cusbg/prankweb.git .```
* Run docker compose ```docker-compose -f docker-compose-local.yml up -d```
* Now you should see prankweb website at ```http://localhost:8020```