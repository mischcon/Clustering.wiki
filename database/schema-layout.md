Database scheme of a cluster is quite simple.

For every uploaded ```.jar``` file a table is created in the database. 

Every created table has following elements:

| **id** | **method** | **params** | **task_status** | **end_state** | **task_result** | **started_at** | **finished_at** | **time_spent** |
| :-: | :-----------: |:-----------: | :-----------------: | :--------------: | :----------------: | :--------------: | :----------------: | :----------------: |
| int | string | string | string | string | string | timestamp | timestamp | int |

### id
* primary key; no other purpose

### method
* name of the task e.g. *'package name + class name + method name'*
* has to be unique

### params
* csv formatted string with following format: *'param1=1; param2=2; ...'*

### task_status
* ```NOT_STARTED``` - initial state; task is added to the database from the ```.jar``` file
* ```RUNNING``` - task is currently executed
* ```DONE``` - task was executed

### end_state
* ```null``` - initial state; task is added to the database from the ```.jar``` file
* ```SUCCESS``` - task was executed successful
* ```FAILURE``` - task failed due to an assertion error
* ```ABANDONED``` - task was not executed due to depedency failure^1
* ```ERROR``` - task failed due to unexpected behaviour

### task_result
* output of the task during / after the execution

### started_at
* when was the task started

### finished_at
* when was the task finished

### time_spent
* how long was the execution of the task
* ```finished_at - started_at``` in sec

^1 If any grouped task fails during the execution then the task which depends on successful execution of this grouped task won't be executed and its end state will be set to ```ABANDONED```.