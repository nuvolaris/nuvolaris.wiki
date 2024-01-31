Nuvolaris Community operator gives the possibility to deploy a simple "scheduler" to invoker repetitive or one shot Openwhisk Actions, as for instance an OpenWhisk action executing a SQL script to create a Postgres Database or inserting reference data.

### How to activate the scheduler

Using `nuv` CLI it is possible to enable the scheduler using

```
nuv config enable --cron

# if nuvolaris is not yet deployed
nuv setup dev cluster

# alternatively if nuvolaris is already deployed
nuv update apply
```

The internal scheduler executes a Job every minutes that starts searching for OpenWhisk actions with special annotations.

### How to deploy a repetitive OpenWhisk action
Let's assume we want to deploy an Openwhisk action to be executed every hour. The action source code it is available in the file `repeated-action.py`.

To deploy the action and instruct Nuvolaris to execute the action every 30 minutes we need to issue a similar command

```
nuv action deploy repeated-action repeated-action.py -a cron "*/30 * * * *"
```