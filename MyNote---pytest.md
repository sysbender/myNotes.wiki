# MyNote - pytest


TOC

### model:

array - setup, the conditions for the test
act - calling some function or method
assert - that some end condition is true


```
# test_with_pytest.py

def test_always_passes():
    assert True
    
def test_always_fails():
    assert False
    
```

## test result
* the system state - python and pytest version
* the rootdir to search under for configuration and tests
* the number of tests the runner discovered
* 
* dot - pass
* F - failed
* E - raised an unexpected exception


## state and dependency management

* implicit - setUp() and tearDown()
* explicit - fixture

fixture 
- are functions that create data or test doubles or initialize some system state for the test suite.
- Any test that wants to use a fixture must explicitly accept it as an argument



## Test Filtering

* Name-based '-k'
* Directory scoping
* Test categorization '-m', create marks or custom labels

## Test Prametrization

input and output are different, but test code are the same.


## Plugin-Based Architecture

