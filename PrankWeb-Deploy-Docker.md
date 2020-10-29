This site describes how to deploy p2rank online using Docker Compose.

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)
* [Install Docker Compose](https://docs.docker.com/compose/install/)
* User *p2rank* with uid 1002, or other. In that case update *docker-compose-production.yml*
* In order to utilize conservation you need to have local copy of 
HSSP and Blast files. Following steps assumes you have all files ready in
```/data/conservation/blast-database``` (
[swissprot](http://skoda.projekty.ms.mff.cuni.cz/www/conservation/2019-09-18-swissprot.tar.gz), 
[trembl](http://skoda.projekty.ms.mff.cuni.cz/www/conservation/2019-09-18-trembl.tar.gz), 
[uniref90](http://skoda.projekty.ms.mff.cuni.cz/www/conservation/2019-09-18-uniref90.tar.gz) ) and 
```/data/conservation/hssp``` (preprocessed [hssp](http://skoda.projekty.ms.mff.cuni.cz/www/conservation/2020-07-17-hssp-output.tar.gz)) 
respectively.

## Install
* Create ```/opt/p2rank-online``` and navigate into this directory.
* Clone git repository ```git clone https://github.com/siret/p2rank-web.git .```
* Run docker compose ```docker-compose -f docker-compose.yml up -d```
* Now you should see p2rank website at ```http://localhost:8080```
