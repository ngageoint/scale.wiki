A batch represents a collection of recipes that should be scheduled for re-processing. The batch definition is a JSON document that defines exactly which recipes will be included in the batch. It will describe things like a date range and specific jobs within a recipe type to queue for execution. It also allows new recipes to be created for existing source files that have never been queued for the recipe type before using the current recipe type trigger rule or a custom batch-specific trigger rule.

Consider the following example that is a request to re-process all recipes in the batch that were originally created within the 2016 calendar year and have since gone through a revision. Additionally, the job names `Job 1` and `Job 2` should also be included even if they have not actually changed since the original recipe type revision. The priority is used to override the original priority of each job type. Lastly, it will create new recipes for all source files that have not already been queued that are plain/text and have the data tags `foo` and `bar`.

**Example batch definition:**

```javascript
{
   "version": "1.0",
   "date_range": {
      "type": "created",
      "started": "2016-01-01T00:00:00.000Z",
      "ended": "2016-12-31T00:00:00.000Z"
   },
   "job_names": [
       "Job 1",
       "Job 2"
   ],
   "priority": 1000,
   "trigger_rule": {
      "condition": {
         "media_type": "text/plain",
         "data_types": [
            "foo",
            "bar"
         ]
      },
      "data": {
         "input_data_name": "my_file",
         "workspace_name": "my_workspace"
      }
   }
}
```

## Batch Definition Specification Version 1.0

**A valid batch definition is a JSON document with the following structure:**

```javascript
{
   "version": STRING,
   "date_range": {
      "type": "created"|"data",
      "started": STRING,
      "ended": STRING
   },
   "job_names": [
      STRING,
      STRING
   ],
   "all_jobs": BOOLEAN,
   "priority": INTEGER,
   "trigger_rule": {
      "condition": {
         "media_type": STRING,
         "data_types": [
            STRING,
            STRING
         ]
      },
      "data": {
         "input_data_name": STRING,
         "workspace_name": STRING
      }
   }
}
```

### **`version`**

> **Type:** JSON String <br>
> **Required:** No <hr>
> Defines the version of the batch specification used. This allows updates to be made to the specification while maintaining backwards compatibility by allowing Scale to recognize an older `version` and convert it to the current version. The default value, if not included, is the latest `version` (currently `1.0`).

### **`date_range`**

> **Type:** JSON Object <br>
> **Required:** No <hr>
> Defines a date range of existing recipes to include in a batch. If not provided, `date_range` defaults to `null` (no date range limit). The `started` and `ended` parameters are each optional by themselves, but at least one of them (or both) must be included in a `date_range` declaration. The JSON object has the following fields:

  * ### **`type`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > Defines the type of the date range. If this parameter is not included, it defaults to the `created` value. The valid types are:

      * **`created`**

        > Matches recipes based on the timestamp of when they were originally created.

      * **`data`**

        > Matches recipes based of the timmestamp of when its input files were collected. 

  * ### **`started`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > Defines the minimum value of the date range filter.  The value should follow the `ISO-8601` datetime standard.

  * ### **`ended`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > Defines the maximum value of the date range filter.  The value should follow the `ISO-8601` datetime standard.
    