# Bulk import of p2rank predictions into prankweb
We need p2rank runtime from docker image. To get there follow [deploy tutorial](./P2Rank-Online-Deploy-Server) but do not run the docker compose command.
Instead run following command:
```
docker run -v /data/p2rank-pdbe:/data/p2rank-pdbe --user=$(id -u ${USER}):$(id -g ${USER}) -it --rm p2rank-online_p2rank-web-runtime bash
```
Where you replece path of the mounted volume and user id (UID) to match your setup.
One you are inside a docker run following command to transform the data
```
python3 import_p2rank_prediction.py \
    --input /data/p2rank-pdbe/p2rank-predictions/ \
    --output /data/p2rank-pdbe/prankweb/ \
    --p2rankUtils /opt/protein-utils/bin/protein-utils
```
Optionaly you may include ```--conservation``` argument if conservation is available. 
Once the data are transformed move content of ```/data/p2rank-pdbe/prankweb/```
to the desired database folder of the defined task. 
