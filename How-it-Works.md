## Overview
Condex uses [Celery](www.celeryproject.org) to handle task execution. When the worker is started it configures the schedule of the tasks

```
$ celery -A Tasks worker -B --loglevel=DEBUG --concurrency=4
```

This will create executors based on the concurrency number. This number should be less than or equal to the number of CPU cores your machine has.

The tasks are defined within Tasks.py and fed into Celery. When the scheduled interval has passed, Celery will put a message onto the configured message queue. The worker will be notified of this message and execute the task specified in the message.

Condex uses [RabbitMQ](https://www.rabbitmq.com/) to handle the message brokering. Condex is configured to connect to the default AMQP port, 5672. 

## Tasks
Every 45 seconds, Condex will use the Bittrex API to get the list of possible coin combinations and it will store the ticker IDs in its database.

Every 50 seconds, Condex will use the Bittrex API to get what's currently in your wallet and store that information in its database.

Every 60 seconds, Condex will examine the information it retrieved earlier to determine if it needs to reallocate coins based on the settings in the index.
