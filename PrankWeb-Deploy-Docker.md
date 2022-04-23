This site describes how to deploy prankweb using Docker Compose.

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)
* [Install Docker Compose](https://docs.docker.com/compose/install/)

## Install with host data persistance and conservation (optional)
Use this to create an instance that:
* Can use conservation.
* Persists data into ```/data/prankweb``` directory.

Steps:
* Create ```/data/prankweb```.
* Create ```/opt/prankweb``` and navigate into this directory.
* If you are running on Windows, watch out for CRLF line endings. One of the images requires Unix-style line endings, so make sure you have properly set up your ```git config core.autocrlf```.
* Clone git repository ```git clone https://github.com/cusbg/prankweb.git .```
* Set environment varaiables ```UID``` and ```GID``` to specify user that should be used by prankweb. It is needed to set their value on Windows as well, although they have no special meaning. Alternatively you can modify the ```docker-compose-develop.yml``` file.
* Set environment variables ```WEB_SERVICE_USER``` and ```WEB_SERVICE_PASSWORD``` for the web server. You can modify the values directly, too. You might also set ```RABBITMQ_DEFAULT_USER``` and ```RABBITMQ_DEFAULT_PASS```, but it is not required.
* [OPTIONAL] [Prepare conservation](./P2Rank-Deploy-Docker#prepare-conservation).
* Run docker compose ```docker-compose -f docker-compose-develop.yml up -d```
* Now you should see prankweb website at ```http://localhost:8020```