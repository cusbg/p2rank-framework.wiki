It is possible to utilize [prankweb](https://github.com/cusbg/prankweb) Docker image to run [p2rank](https://github.com/rdk/p2rank) locally.

## Prerequisities
* [Install Docker](https://docs.docker.com/get-docker/)

## Install
* Create ```prankweb``` directory and navigate to it.
* Clone git repository ```git clone https://github.com/cusbg/prankweb.git .```
* Build docker image ```docker build --build-arg UID=$(id -u ${USER}) --build-arg GID=$(id -g ${USER}) -t p2rank -f p2rank-runtime/Dockerfile .```

## Prepare conservation
This step is optional, it is required only if you plan to use conservation.
The conservation pipeline utilizes multiple sequence alignment (MSA).
In order to compute MSA a BLAST database is required.
By default, the following databases are used:
* swissprot
* uniprot50
* uniprot90
Those databases require around 100GB of free space. In order to prepare them, 
run following command 
```
docker run -v {PATH-TO-DATABSE-DIRECTORY}:/data/conservation/blast-database --rm p2rank python3 /opt/conservation/prepare_database.py
```
where ```{PATH-TO-DATABSE-DIRECTORY}``` points to the directory where a BLAST database should be created on your machine. 
Keep in mind, that there must be at least 100GB of free space. The directory should exist and the user must have write privileges.

## Run the p2rank docker
Now you are ready to enter the p2rank Docker image. 
The easiest way is to mount the current directory into docker, so the local data can be shared between the Docker container and your host computer.
You can start the Docker image using the following command:
```
docker run -v $(pwd):/data/host -it --rm p2rank bash
```
If you want to use conservation use the following command instead:
```
docker run -v {PATH-TO-DATABSE-DIRECTORY}:/data/conservation/blast-database -v $(pwd):/data/host -it --rm p2rank bash
```
You can find your data in ```/data/host``` directory inside the docker. 
Use the following command to terminate the container:
```
exit
```


## How To: Run p2rank for a molecule with a specified PDB ID
Start the docker using:
```
docker run -v {PATH-TO-DATABSE-DIRECTORY}:/data/conservation/blast-database -v $(pwd):/data/host -it --rm p2rank bash
```
Now we are inside the Docker container, so first, we navigate to the shared directory.
```
cd /data/host
```
And run p2rank for the PDB record with ID 2SRC.
```
python3 /opt/p2rank-runtime/run_p2rank.py --pdb 2SRQ --output ./2SRC-from-remote --conservation
```
The argument ```--conservation``` is optional.

## How To: Run p2rank for a local PDB file
First, download the structure to the current directory in the host machine.
```
wget https://files.rcsb.org/download/2SRC.pdb
```
Start the docker using:
```
docker run -v {PATH-TO-DATABSE-DIRECTORY}:/data/conservation/blast-database -v $(pwd):/data/host -it --rm p2rank bash
```
Now we are inside the Docker container, so first, we navigate to the shared directory.
```
cd /data/host
```
In this directory you can see your file, so start p2rank.
```
python3 /opt/p2rank-runtime/run_p2rank.py --pdb-file 2SRC.pdb --output ./2SRC-from-local --conservation
```
The argument ```--conservation``` is optional.

## How To: Use p2rank Docker to compute conservation
First, we need to get FASTA sequence for a structure. 
The following command downloads a FASTA sequence into the current directory.
```
wget https://www.rcsb.org/fasta/entry/2SRC
```
Start the docker using:
```
docker run -v {PATH-TO-DATABSE-DIRECTORY}:/data/conservation/blast-database -v $(pwd):/data/host -it --rm p2rank bash
```
Now we are inside the Docker container, so first, we navigate to the shared directory.
```
cd /data/host
```
Next, we can compute the conservation, keep in mind that you need the BLAST database for this step.
```
python3 /opt/conservation/conservation.py --input 2SRC --output 2SRC-conservation --working 2SRC-conservation-working
```






