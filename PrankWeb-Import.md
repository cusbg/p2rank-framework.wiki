# Bulk import of p2rank predictions into PrankWeb

This tutorial describes how to use pre-computed predictions in the webserver. That means when a user would like to obtain a prediction for a protein for which the prediction has been precomputed, that prediction will be used instead of running P2Rank. This is useful when, for example, we precompute predictions for another resource, such as PDBe-KB, and we need to have a stable version of those predictions that could be linked from that resource.

We need p2rank runtime from docker image. To get there follow the [deploy tutorial](./P2Rank-Online-Deploy-Server) but do not run the docker compose command.
Instead run the following command:
```shell
docker run -v /data/p2rank-pdbe:/data/p2rank-pdbe --user=$(id -u ${USER}):$(id -g ${USER}) -it --rm p2rank-online_p2rank-web-runtime bash
```
Where you replace the path of the mounted volume and user id (UID) to match your setup.
Once you are inside a docker run the following command to transform the data:
```shell
python3 import_p2rank_prediction.py \
    --input /data/p2rank-pdbe/p2rank-predictions/ \
    --output /data/p2rank-pdbe/prankweb/ \
    --p2rankUtils /opt/protein-utils/bin/protein-utils
```
Optionally, you may include ```--conservation``` argument if conservation is available. 
Once the data are transformed move content of ```/data/p2rank-pdbe/prankweb/```
to the desired database folder of the defined task. 
