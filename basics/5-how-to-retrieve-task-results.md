## Where do I need find task results of a specific `.jar` file?

First of all you have to visit following website (ip of your cluster master node) e.g. `http://192.168.0.1:8080/api/reporting`.
There you will find all available task sets that are/were executed on the cluster. Task sets are usually named after your `.jar` file name w/ a timestamp (when it was added to cluster). Links to the each task set are sorted in descending order.

---

## How do I know if my task succeed or failed?

After selecting one specific task set (tasks from your `.jar` file) you will be directed a website containing a table w/ all results of `DONE` tasks, please refer to the image below.  

---

![task_results](/uploads/11846b7431dceda32e48c3edc097e930/task_results.png)

