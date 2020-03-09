The Web UI of PrimerServer2 is based on [Flask](http://flask.pocoo.org/). Therefore it is a little more complex than the legacy PrimerServer.

# Test (Please do it first)
## Install
```
$ git clone https://github.com/billzt/PrimerServer2.git
$ cd PrimerServer2
$ python3 -m venv venv # (it is recommended it run FLASK app in a virtual environment)
$ . venv/bin/activate
$ python3 setup.py develop
```

## Configure a database directory
In this step, we need to configure a database directory to place our template files and BLAST databases. This directory must be writable by the current user.
```
$ primerserver-config
```
After running the command, the configure file in JSON format `~/.primerserver.json` is generated. Edit this file to specify a template directory:
```json
{
    "cpu": 2,
    "templates_directory": "/put/your/template/directory/here", 
    "templates": {
        "example.fa": {
            "IDs": "seq1, seq2",
            "description": "Example Database",
            "group": "example"
        },
        "example2.fa": {
            "IDs": "seq1, seq2",
            "description": "Example Database 2",
            "group": "example"
        }
    }
}
```

## Run
```
$ flask run
```
If you see the following information like this:
```
 * Serving Flask app "primerserver2.web" (lazy loading)
 * Environment: development
 * Debug mode: on
 * Running on http://0.0.0.0:5000/ (Press CTRL+C to quit)
 * Restarting with stat
 * Debugger is active!
 * Debugger PIN: XXX-XXX-XXX
```
Then you can open your browser, and visit: http://your.IP.address:5000 .Good luck!

# Product
We recommend you to read https://flask.palletsprojects.com/en/1.1.x/deploying/#deployment to know something about how to deploy the flask app to web servers such as Apache.