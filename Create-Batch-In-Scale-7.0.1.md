The Scale 7.0.1 UI does not support creating a new batch as the batch capability has been updated to utilize the new dataset feature. A new batch may be created through the API. This guide details the process and sample JSON that may be sent to the Scale 7.0.1 REST APIs to manually create a new batch.

## Step 1: Create the dataset to be used in the batch
Unless an existing batch is being re-processed, batches in Scale 7 utilize the new dataset capability to define the data on which a batch will run. Datasets are created through the new /v6/datasets REST API endpoint.

### A. Define a new dataset
```
{
   "title": "My Dataset",
   "description": "My Dataset Description",
   "definition": {
     "global_data": {
        "files": {"input_a": [1234], "input_b": [1235, 1236]},
        "json":  {"input_c": 999, {"input_d": {"greeting": "hello"}}}
     },
     "global_parameters": { 
        "files": [{"name": "input_a"}, {"name": "input_b", "media_types": ["application/json"], "required": false, "multiple": True}],
        "json":  [{"name": "input_c", "type": "integer"}, {"name": "input_d", "type": "object", "required": false}]
     },
     "parameters": {
        "files": [{"name": "input_e" }, {"name": "input_f", "media_types": ["application/json"], "required": false, "multiple": true}],
        "json":  [{"name": "input_g", "type": "integer"}, {"name": "input_h", "type": "object", "required": false}]
     }
   }
}
```
See the [Dataset Documentation Page](http://ngageoint.github.io/scale/docs/rest/v6/data.html#v6-create-dataset) for details on each field. 

### B. Add members to the dataset
Once a dataset is defined and has an id, individual dataset members may be added. A daataset member matches a parameter to specific files or JSON values.

The following JSON may be used to add multiple specific file members to a dataset. This JSON matches the INPUT_FILE parameter to an INPUT_FILE parameter name of the specified recipe type. POST to the /v6/datasets/{id}/members endpoint to add dataset members.
```
{
   "data": [
      {
          "files": {"INPUT_FILE": [123]},
          "json": {}
      }
      {
          "files": {"INPUT_FILE": [456]},
          "json": {}
      }
   ]
}
```

To quickly add members based on certain criteria (date range, job types etc), the *data_template* option may be used. See the [Dataset Member Documentation](http://ngageoint.github.io/scale/docs/rest/v6/data.html#v6-create-dataset-members) for available filters.

The following provides an example that matches all files that were modified in the month of July:
```
{
   "data_template": {
      "files": {"INPUT_FILE": "FILE_VALUE"}, "json": {}
   },
   "modified_started": "2019-07-01T00:00:00.000Z",
   "modified_ended": "2019-07-01T00:00:00.000Z"
}
```
Using the *dry_run* field in addition to the *data_template* will return a list of all files that will be matched. This is useful to preview what data will be associated with the dataset.

## Step 2: Create a new batch
To create a new batch, POST a batch definition to /v6/batches. See the [Batch Documentation](http://ngageoint.github.io/scale/docs/rest/v6/batch.html) for more information.

The following sample JSON will create a new batch using the dataset with the id 1:
```
{
   "title": "My Batch",
   "description": "My Batch Description",
   "recipe_type_id": 208,
   "definition": {
      "dataset": 1,
      "supersedes": true,
      "forced_nodes": {
         "all": true
      }
   },
   "configuration": {
      "priority": 100
   }
}
```

A new batch may be created from an existing batch. This will just re-run all the recipes in the previous batch. The definition to create a batch from an existing batch is:
```
{
   "title": "My Batch",
   "description": "My Batch Description",
   "recipe_type_id": 208,
   "definition": {
      "previous_batch": {
         "root_batch_id": 104
      }
   },
   "configuration": {
      "priority": 100
   }
}
```

## Step 3: Watch batches run
Once a batch has been created, it is automatically queued to begin processing. Status may be viewed by navigating to the batches view page in the Scale UI (selecting Processing -> Batches from the main menu). Progress may also be viewed through the API by navigating to /v6/batches/{id}.