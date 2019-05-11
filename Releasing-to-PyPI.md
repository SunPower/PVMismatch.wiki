##  Create ~/.pypirc file as
```
[distutils] 
index-servers=pypi

[pypi] 
username:
password:
```

## Upload to PyPi channel
>>:PVMismatch$ python setup.py sdist bdist_wheel upload