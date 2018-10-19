The recipe data is a JSON document that defines the actual data and configuration on which a recipe will run. It will describe all of the data being passed to the recipe’s inputs, as well as the workspace for storing the output for all of the recipe’s jobs. The recipe data is required when creating and queuing a recipe.

**Example recipe data:**

```javascript
{
   "version": "1.0",
   "input_data": [
      {
         "name": "image",
         "file_id": 1234
      },
      {
         "name": "georeference_data",
         "file_id": 1235
      }
   ],
   "workspace_id": 12
}
```

The `input_data` value is a list detailing the data to pass to each input in the recipe. In this case the input called `image` that takes a PNG image file is being passed a file from the Scale system that has the unique `ID` 1234, and the input called `georeference_data` which takes a CSV file is being passed a Scale file with the `ID` 1235. The `workspace_id` value indicates that any files produced by the jobs in the recipe should be stored in the workspace with the unique `ID` 12. Continue reading to see all of the options for the Recipe Data Specification.

## Recipe Data Specification Version 1.0

**A valid recipe data is a JSON document with the following structure:**

```javascript
{
   "version": STRING,
   "input_data": [
      {
         "name": STRING,
         "value": STRING
      },
      {
         "name": STRING,
         "file_id": INTEGER
      },
      {
         "name": STRING,
         "file_ids": [
            INTEGER,
            INTEGER
         ]
      }
   ],
   "workspace_id": INTEGER
}
```

