Dekoratorių užduočių atsakymai:

1
```python
def args_limited(func):
    def wrapper(*args, **kwargs):
        if (len(args) + len(kwargs)) > 2:
            return "Too many arguments"
        return func(*args, **kwargs)

    return wrapper
```
2
```python
def strings_only(func):
    def wrapper(*args, **kwargs):
        for arg in args:
            if not type(arg) is str:
                return "All args must be of type string!"
        for kwarg in kwargs.values():
            if not type(kwarg) is str:
                return "All kwargs must be of type string!"
        return func(*args, **kwargs)

    return wrapper
```

3 (visa programa):

```python
from functools import wraps
from time import time
import requests


def speed_test(fn):
    wraps(fn)
    def wrapper(*args, **kwargs):
        start_time = time()
        fn(*args, **kwargs)
        end_time = time()
        runtime = end_time - start_time
        print(f"Function's '{fn.__name__}', with given parameters {args} runtime: {round(runtime, 2)}s")
    return wrapper


@speed_test
def get_status(website):
    r = requests.get(website)
    print(r.status_code)


get_status('http://python.org')

@speed_test
def prime_finder(given_range):
    final_list = []
    for num in range(given_range):
        if num > 1:
            for i in range(2,num):  
                    if (num % i) == 0:  
                        break
            else:  
                final_list.append(num)
    return final_list

prime_finder(10000)
```