Welcome to the pyslurm wiki!

these are just some personal notes so I don't forget anything. It is not intended to serve as documentation of any kind 

### Software stack

- Linux: CentOS 7 minimal
- Slurm: 14.10.3
- Cython: 0.21.1 http://cython.org/#download


#### Configuration

Cython
```
yum install -y python-devel
python setup.py install
```




### Some info

PySlurm is still very much a work in progress and the API and returned data types may change whilst development ideas are being tested.

* [Build and Test](Running-a-local-user-installation)

* [Profile Times](Profile-Times)



###Tests

#### debug_levels.py
This requires to have log levels enabled. To do so, in slurm.conf

```
SlurmSchedLogLevel=1
SlurmSchedLogFile=/tmp/sched.log
```
and then, load new config with 
```bash
scontrol reconfigure
```

And now it works. It is apparently the same command that scontrol employes internally, as error messages are identical.

