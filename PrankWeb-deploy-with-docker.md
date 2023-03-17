What are you going to learn here:
* how to run prankweb locally using Docker compose

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)
  You can check using command:
  ```shell
  docker info
  ```

## Steps
* Clone git repository to empty directory.
  ```shell
  git clone https://github.com/cusbg/prankweb.git .
  ```
* Create Docker mounts.
  Please update the paths to the ```tmp``` directory to reflect your setup.
  ```bash
  docker volume create --name prankweb_rabbitmq --opt type=none --opt device=/tmp/rabbitmq --opt o=bind
  docker volume create --name prankweb_conservation --opt type=none --opt device=/tmp/conservation --opt o=bind
  docker volume create --name prankweb_predictions --opt type=none --opt device=/tmp/predictions --opt o=bind
  docker volume create --name prankweb_services --opt type=none --opt device=/tmp/services --opt o=bind
  ```
  If you are running using Linux system, keep in mind that the directories must be writable for user 5988:5988.
  Alternatively variables ```UID``` and ```GID``` to specify user before building the images.
* Optional step.
  Create ```.env``` file in the directory and set environment variables:
  * 
  * 
  * 
* Build images.
  ```shell
  docker compose build
  ```
* Download conservation file(s) using following command this may take a while.
  Be aware that you need about 30GB of space.
  ```bash
  docker compose run --rm executor python3 /opt/hmm-based-conservation/download_database.py
  ```
* Finally, you can start the application using.
  ```bash
  docker compose up
  ```
* You should be able to see the frontend at [localhost:8020](http://localhost:8020).


* Set environment varaiables ```UID``` and ```GID``` to specify user that should be used by prankweb. It is needed to set their value on Windows as well, although they have no special meaning. Alternatively you can modify the ```docker-compose-develop.yml``` file.
* Set environment variables ```WEB_SERVICE_USER``` and ```WEB_SERVICE_PASSWORD``` for the web server. You can modify the values directly, too. You might also set ```RABBITMQ_DEFAULT_USER``` and ```RABBITMQ_DEFAULT_PASS```, but it is not required.
