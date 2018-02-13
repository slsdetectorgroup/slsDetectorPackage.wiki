Source code and installation instructions can be found [here.](https://github.com/slsdetectorgroup/sls_detector)

Documentation can be found [here.](https://slsdetectorgroup.github.io/sls_detector/)

**Usage**

```python
from sls_detector import Eiger
d = Eiger()
d.exposure_time = 1.0
d.acq()
```