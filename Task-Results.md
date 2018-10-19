The task results JSON document describes the results of all tasks once a job execution has finished (reached a terminal state).

## Task Results Specification Version 1.0

**A valid task results is a JSON document with the following structure:**

```javascript
{
   "version": STRING,
   "tasks": [{
      "task_id": STRING,
      "type": STRING,
      "was_launched": BOOLEAN,
      "launched": STRING,
      "was_started": BOOLEAN,
      "started": STRING,
      "was_timed_out": BOOLEAN,
      "ended": STRING,
      "status": STRING,
      "exit_code": INTEGER
   }]
}
```

### **`version`**

> **Type:** JSON String <br>
> **Required:** No <hr>
> Defines the version of the configuration specification used. This allows updates to be made to the specification while maintaining backwards compatibility by allowing Scale to recognize an older `version` and convert it to the current version. The default value, if not included, is the latest `version` (currently `1.0`).

### **`tasks`**

> **Type:** JSON Array <br>
> **Required:** No <hr>
> Array of objects that describe each task in the execution. Each task object has the following fields:

  * ### **`task_id`**

    > **Type:** String <br>
    > **Required:** Yes <hr>
    > Defines the unique Scale ID for the task.

  * ### **`type`**

    > **Type:** String <br>
    > **Required:** Yes <hr>
    > Defines the type of the task and only has the following valid values: `pull`, `pre`, `main`, or `post`.

  * ### **`was_launched`**

    > **Type:** Boolean <br>
    > **Required:** Yes <hr>
    > Indicates whether the task was launched.

  * ### **`launched`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > `ISO-8601` formatted datetime describing when the task was launched.

  * ### **`was_started`**

    > **Type:** Boolean <br>
    > **Required:** No <hr>
    > Indicates whether the task started running.

  * ### **`started`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > `ISO-8601` formatted datetime describing when the task started running.

  * ### **`was_timed_out`**

    > **Type:** Boolean <br>
    > **Required:** No <hr>
    > Indicates whether the task timed out.

  * ### **`ended`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > `ISO-8601` formatted datetime describing when the task ended.

  * ### **`status`**

    > **Type:** String <br>
    > **Required:** No <hr>
    > Describes the final status of the task. The valid values are `FAILED`, `COMPLETED`, and `CANCELED`.

  * ### **`exit_code`**

    > **Type:** Integer <br>
    > **Required:** No <hr>
    > Describes the exit code returned by the task execution.
