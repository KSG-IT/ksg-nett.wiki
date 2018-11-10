# Beginner

Python is a programming language. Some people say it is better than other programming languages, and some say it is worse. What is true is that it is a fairly easy language to learn.

Since there already exists excellent tutorials on python (like the ones I have linked to below), I urge you to check out these instead of me trying to recreate them here.

# Intermediate

There are currently two major versions versions of python: 2 and 3. There is a shift towards discontinuing version 2 (we use version 3, btw.)

Python is a strongly, dynamically typed language.

# Advanced 

You might notice function declarations that look like this:

```python
def my_function(self, instance, *args, **kwargs):
    ...
```

This means that we know that `self` and `instance` are passed into the function, but that we also accept other arguments to be passed in. `*args` represents _positional arguments_, i.e. arguments that contain just a value, e.g. `42` or `"Tormod"`. `**kwargs` represents _keyword arguments_, which are arguments with a corresponding keyword associated, e.g. `value=42` or `name="Tormod"`.   
The asterisks (*) mean that we accept as many arguments as we want, with one meaning positional and two meaning keyword. However, they do have to adhere to the order defined, which in this case is positional argument first, keyword argument second. For the above function, this means that
```python
self.my_function(my_instance, 42, "Tormod", value=42, name="Tormod")
```
is valid, but 
```python
self.my_function(instance=my_instance, value=42, "Tormod", 42, name="Tormod")
```
is not.


***


Learn more:
* [A great video introduction to python (10 videos totaling 45 minutes)](https://www.youtube.com/playlist?list=PLlcnQQJK8SUjW_HiBWhZ_XOfCq9Hu0aeY)
* [Step-by-step introduction to python concepts](https://www.tutorialspoint.com/python/index.htm)
* [Official python documentation](https://docs.python.org/3.6/)