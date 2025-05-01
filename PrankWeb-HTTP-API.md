HTTP API documentation has been moved to [documentation/prankweb.open-api.yaml](https://github.com/cusbg/prankweb/blob/main/documentation/prankweb.open-api.yaml) in [prankweb] repository.

The documentation focuses on reading data about existing tasks and predictions.
If you are interested in a prediction for a particular structure with PDB ID or a prediction of a custom structure, please refer to the next section.

## Creating a prediction
You can employ prankweb API to execute a prediction of a structure from PDB or for your custom structure. 

### Prediction for PDB structure
To start a prediction for PDB sourced structure you need to ask for data about the given prediction. While this is not aligned with the best practices we keep this for backward compatibility. So please, do not rely on this too much.

For example, to start a prediction for `2SRC` using `v4-conservation-hmm` database you can use the following command:
```sh
curl "https://prankweb.cz/api/v2/prediction/v4-conservation-hmm/2SRC"
```

This approach is supported by databases: `v4`, `v4-conservation-hmm`, `v4-alphafold`, and `v4-alphafold-conservation-hmm`.

### Prediction for a custom structure
To start a prediction on a custom structure you need to execute POST at `api/v2/prediction/v4-user-upload`. 
The post must be of a type `multipart/form-data` with:
- structure - a PDB or CIF structure file with an extension
- configuration - a file named `configuration.json`.

The `configuration.json` must be of the following structure:
```json
{
  "$schema": "https://json-schema.org/draft/2020-12/schema",
  "type": "object",
  "required": ["chains", "structure-sealed", "prediction-model"],
  "properties": {
    "chains": {
      "type": "array",
      "description": "If not empty the prediction is executed using a structure with only given chains."
    },
    "structure-sealed": {
      "type": "boolean",
      "description": "Must be true when 'chains' is empty and false otherwise."
    },
    "prediction-model": {      
      "type": "string",
      "description": "Type of model to use for the prediction.",
      "enum": ["default", "alphafold", "conservation_hmm", "alphafold_conservation_hmm"]
    }
  }
}

```

Consider we have files `2src.cif` and `configuration.json` with content:
```json
{"chains":[], "structure-sealed": true, "prediction-model": "conservation_hmm"}
```

We can start the prediction using the command:
```sh
curl -F structure=@2src.cif -F configuration=@configuration.json  "https://prankweb.cz/api/v2/prediction/v4-user-upload"
```
We get back a JSON with fields "database" and "id", which we can use to query for prediction details as described in the  [documentation/prankweb.open-api.yaml](https://github.com/cusbg/prankweb/blob/main/documentation/prankweb.open-api.yaml).

For response 
```json
{"created":"2025-05-01T07:21:35","database":"v4-user-upload","id":"2025-05-01-07-21-35-CEAC6448-1D63-492B-9743-9F78D347ECAF","lastChange":"2025-05-01T07:21:35","metadata":{},"status":"queued"}
```
we can then query for status using 
```sh
curl "https://prankweb.cz/api/v2/prediction/v4-user-upload/2025-05-01-07-21-35-CEAC6448-1D63-492B-9743-9F78D347ECAF"
```
Please keep in mind that given above are just examples, and they may not work once the prediction is removed.

If you would like to run a larger number of predictions, please consider running prankweb locally.
Please refer to the [PrankWeb deploy with Docker](./PrankWeb-deploy-with-Docker) for more details.