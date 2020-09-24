# RAI
Install RAI and dependencies at your virtualevn.
The python3 being the default it causes trouble for now with RAI so the following helps before you run `rai`.
```
export PYTHONPATH=/usr/lib/python2.7/dist-packages:$PYTHONPATH
```

hence one can create an alias in the `~/.bashrc` or `~/.bash_aliases`:
```
alias rai='export PYTHONPATH=/usr/lib/python2.7/dist-packages:$PYTHONPATH && rai'
```

Recommended (not tested yet)

Most probably you can just use a virtual environment and add to it your pre-installed debian pyqt5
```
source python27/bin/activate
pip install vext.pyqt5
```