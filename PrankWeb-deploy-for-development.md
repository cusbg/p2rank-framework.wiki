This page describe how you can run PrankWeb locally, we recommend using this only for developers.
While this option can be used to run PrankWeb on server as well, we recommend using [Docker based deployment](./PrankWeb-Deploy-Docker) instead.

The PrankWeb [consists of several components](./PrankWeb-Architecture).
As a results it is possible to deploy only some components.
In fact the recommended approach is to use Docker to run the whole environment.
On the developer machine we suggest to prepare data/command to run particular component in isolation.

In rest of this page, we describe how to deploy selected components in a standalone mode and how multiple components can be connected.
Please keep in mind, that this setup requires manual modification of some files in the repository.

## API Gateway
As this component is a configuration of Nginx, you need [Nginx](https://www.nginx.com/) instance to run it. 

## Frontend
This component has configuration in ```frontend/server/configuration.js```. 
Besides the port the two other properties can be used to set data source.
In order to run this component in standalone mode you might delete the ```proxy-service``` property and set ```proxy-directory``` to directory with data. On the contrary, you may use the [running prankweb instance](https://prankweb.cz) as the ```proxy-service```.

If you are using ```proxy-directory```, the directory should contains folder ```database``` with subdirectories for given task definitions. For example ```v1```, ```v1-conservation```, etc..
The content is the same as for ```\data\prankweb\task\database``` inside a Docker.

Once the configuration is ready you can navigate into the ```frontend``` directory and install dependencies using:
```npm ci```

Next you can run the frontend in development mode using:
```npm run dev```

You can now open your browser on localhost and port from the configuration (default: [http://localhost:8075](http://localhost:8075)) and you should see PrankWeb homepage.

## Protein-utils
This component is used by other scripts, you can run it from the command line.
Please see ```runtime/run_p2rank_task.py``` for more information on how is the protein-utils executed.

## Execution script
The entry point for running predictions. Execution is done via Flower, RabbitMQ and Celery.

## Conservation pipeline
The entry script is ```conservation/conservation.py```, this component has no tight integration to the rest of the application.
It does require the BLAST database and other tools to be available. 

## P2Rank
Can be executed and developed as described in [P2Rank](https://github.com/rdk/p2rank) repository.

If you updated all the needed information, you should be able to easily run predictions without the conservation. 
If you want to run predictions with conservation you need to provide all the tools and databases required by the conservation pipeline.









