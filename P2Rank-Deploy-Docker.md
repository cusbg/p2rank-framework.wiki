It is possible to utilize [prankweb](https://github.com/cusbg/prankweb) Docker image to run [p2rank](https://github.com/cusbg/p2rank) locally.

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)
* [Install Docker Compose](https://docs.docker.com/compose/install/)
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
* Run docker compose ```docker-compose -f docker-compose.yml build```

## Run
You are now ready to start the Docker image and use it to run P2Rank.
Navigate to directory with your data directory. And run following command:
```
docker run -v /data/conservation:/data/conservation -v $(pwd):/data/host --user=$(id -u ${USER}):$(id -g ${USER}) -it --rm p2rank-web_p2rank-web-runtime bash
```
where ```/data/conservation``` contains the conservation data. If you do not plan to use
conservation run following command instead:
```
docker run -v $(pwd):/data/host --user=$(id -u ${USER}):$(id -g ${USER}) -it --rm p2rank-web_p2rank-web-runtime bash
```
You should now be inside the Docker, congratulation. First you need to navigate to your
data directory using:
```
cd /data/host
```
Now you are ready to run ```/opt/p2rank-runtime/run_p2rank.py``` script and execute p2rank.
Let us assume that you have file named ```2SRC.pdb``` in your directory, use following command to execute 
P2Rank without conservation:
```
/opt/p2rank-runtime/run_p2rank.py --pdb-file 2SRC.pdb --output ./2SRC
```
of the following command to include conservation:
```
/opt/p2rank-runtime/run_p2rank.py --pdb-file 2SRC.pdb --output ./2SRC --conservation
```







