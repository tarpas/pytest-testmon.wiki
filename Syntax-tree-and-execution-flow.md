As python is very dynamic, the concept of affected and unaffected tests is quite counter-intuitive. This page  explains what *testmon* tries and what it does not try to achieve. There is no heuristics involved. The limits of this method are pretty much derived from the limits of coverage.py ([things that cause trouble](http://nedbatchelder.com/code/coverage/trouble.html))


Having test_s.py:

    def add(a, b):
        return a + b
    
    def subtract(a, b):
        return a - b

    det test_add(a, b):
        assert add(1, 2) == 3

If you run `coverage run -m pytest test_s.py::test_add` you'll get: 

    > def add(a, b):
    >     return a + b
      
    > def subtract(a, b):
    !     return a - b
      
    > def test_add():
    >     assert add(1, 2) == 3

Even in dynamic programing language like Python you can change the unexecuted line `!     return a - b`
to `nuclear_bomb.explode()` and it still won't affect running test_s.py::test_add at all. 

In our example 1 method body is executed by a single test, and 1 is not. In a big project with reasonable level of component coupling there is going to be e.g. 10 method bodies executed and 1000 not executed. 