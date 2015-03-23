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

Python is very dynamic, but even in Python you can change the unexecuted line `!     return a - b`
to `nuclear_bomb.explode()` and it still won't affect running test_s.py::test_add at all. In fact the body of subtract(a, b) can change to anything as long as the definition doesn't change.

The same is true for classes. (and I suspect for 'for', 'while', 'with', 'try-except' blocks too)
