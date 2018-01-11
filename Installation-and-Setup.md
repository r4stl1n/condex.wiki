### Installation Instructions

Requirements:
* Linux Operating System (Ubuntu 16.04 Prefered)
* [RabbitMQ](https://www.rabbitmq.com/) Installed
* Python installed - this app should work with both Python 2.7 and Python 3
* pip installed

Optional for testing, recommended for production:
* one of mySQL or postgresql [info](https://github.com/R4stl1n/condex/wiki/Database-Configuration)

##### Configure your Bittrex API key
1. Create a copy of the configuration template
```
$ cp config/CondexConfig.py.template config/CondexConfig.py
```
2. edit the configuration file and paste your Bittrex public API key in BITTREX_PUB and your secret key in BITTREX_SEC

##### Setup Commands
Open a terminal and type the following:
```text
$ git clone git@github.com:R4stl1n/condex.git

$ cd condex

$ virtualenv --python=python2.7 .env (where python.27 is the path to your python 2.7 interpreter)

or for python 3
$ python3 -m venv .env

$ source .env/bin/activate

$ pip install  -r requirements.txt

$ python main.py
```

In one terminal run the following:

```text
$ cd condex

$ screen

$ source .env/bin/activate

$ celery -A Tasks worker -B --loglevel=INFO --concurrency=1 -Q Condex-Update-Queue -n Condex-Update-Worker

<Hit Key Combination> Ctrl+a+d

```

In another terminal run the following:
```text
$ cd condex

$ screen

$ source .env/bin/activate

$ celery -A Tasks worker --loglevel=INFO --concurrency=8 -Q Condex-Trade-Queue -n Condex-Trade-Worker

<Hit Key Combination> Ctrl+a+d

```
##### Notes
Only the celery task is required for your index to continue to be managed. The condex main frontend main.py is only required for modifying and maintaining the index fund.