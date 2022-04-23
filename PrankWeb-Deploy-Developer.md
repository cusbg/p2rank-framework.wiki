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

## Task-runner
See instructions in [task-runner](https://github.com/skodapetr/task-runner) repository.
You need to set template path to ```task-runner``` template directory in this repository.
For some templates (```v2-*```) you need to update paths to the scripts.

## Protein-utils
This component is used by other scripts, you can run it from the command line.
Please see ```runtime/run_p2rank_task.py``` for more information on how is the protein-utils executed.

## Execution script
The entry point for running predictions. 
See tasks definitions in ```task-runner``` directory to find exact arguments to run with.
If you are not sure about the input data use *frontend* and *task-runner* components to create one for you.

## Conservation pipeline
The entry script is ```conservation/conservation.py```, this component has no tight integration to the rest of the application.
It does require the BLAST database and other tools to be available. 

## P2Rank
Can be executed and developed as described in [P2Rank](https://github.com/rdk/p2rank) repository.

## Frontend & Task-runner
Take a look on how to run both components in standalone mode. 
The next step is to update the configuration for frontend, where ```proxy-runner-service``` configuration property is set to the port used by task-runner. 
The ```proxy-runner-directory``` can be removed.

In the next step modify the paths in the template directory, or replace them with your dummy scripts.
Once definitions are ready you can start task-runner, as described above. 

Next you can start frontend component, as described above. 

If you updated the paths, you should be able to easily run predictions without the conservation. 
If you want to run predictions with conservation you need to provide all the tools and databases required by the conservation pipeline.









