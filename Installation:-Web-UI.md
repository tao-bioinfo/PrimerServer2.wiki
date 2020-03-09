The Web UI of PrimerServer2 is based on [Flask](http://flask.pocoo.org/). Therefore it is a little more complex than the legacy PrimerServer.

# For test (Please do it first)
## Install
```
    git clone https://github.com/billzt/PrimerServer2.git
    cd PrimerServer2
    python3 -m venv venv # (it is recommended it run FLASK app in a virtual environment)
    . venv/bin/activate
    python3 setup.py develop
```

## Configure a database directory
In this step, we need to configure a database directory to place our template files and BLAST databases. This directory must be writable by the current user.
```

```
