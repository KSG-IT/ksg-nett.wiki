# Beginner

Django is a piece of server-side software that allows us to create web applications. It's a framework that is written in Python, which means we can use both normal python and custom made django functions. 

Using django, it's easy to make our application accessible from the web. It also acts as an intermediary between the application and our database, which allows our application to access and store user data.

There are three important concepts in django:
1) **Models:** What specific data we want to store in our database
2) **Views:** How we want users to interact with our application
3) **Templates:** How the web application should look like in the browser

To create a web application using django, we start with a folder called the _project_. Inside this, we create various folders called _apps_, which are modules that concern different parts of our application. One of the apps will always be called the same as the project; this is the "project app" where settings and common functionality is stored. 

Inside each app we define the logic for the three concepts mentioned previously: Logic for the models and views  are contained inside their own python file, usually called `models.py` and `views.py`, respectively. Templates are created as html files, and stored in a common folder called `templates/<app_name>/`. A typical django project, like ksg-nett, will thus look like this:

```python
ksg-nett/
    economy/
        templates/
            economy/
                bank_account_page.html
        __init__.py
        models.py
        views.py
    ksg-nett/
        __init__.py
        settings.py
    manage.py
```
(Note that all folders inside our project need to contain an empty python file named `__init__.py`)


Inside our project folder is a file named `manage.py`. This is used to run administrative commands directly to our django server. In order to use it, you run it like a normal python script with the command you would like to run.
```bash
python manage.py <command> <any additional arguments>
```
Example commands are `createsuperuser` (create new admin user), `makemigrations` (create a database migration, which is explained later) and `startapp` (create a new app in our project).

# Intermediate

Let's go a bit in depth on the most important django concepts and terminologies

### Models

We use models to define what data fields and relations we want to store in our database.
Django supports a multitude of field types, e.g. strings, integers, floats and booleans. Relations between models can be either one-to-one, many-to-one (foreign key), or many-to-many.

A typical model looks like this:

```python
from django.db import models

class MyModel(models.Model):
    text = models.CharField()
    number = models.IntegerField()
    boolean = models.BoolField()
	
    one_to_one_relation = models.OneToOneField('AnotherModel')  # MyModel entries cannot reference AnotherModel entries more than once
    many_to_one_relation = models.ForeignKey('AnotherModel')  # Multiple MyModel entries can reference the same AnotherModel entry
    many_to_many_relation = models.ManyToManyField('AnotherModel')  # Multiple MyModel entries can reference multiple AnotherModel entries
```

Using the django _object-relational mapper_ (ORM), we can load database entries into memory as _objects_ and process them. There are two ways to retrieve objects, while specifying the field values we want:  
1) Retrieve _one_ matching object using `get`, e.g. `get(text="Tormod")`
2) Retrieve a `queryset` (list) of matching objects using `filter` or `exclude`, e.g. `filter(text="KSG")`

All ORM methods are accessed through the model's _manager_, which as default is called `objects`. Typical queries look like:

```python
from app.models import MyModel

object = MyModel.objects.get(text="Tormod")

object_queryset = MyModel.objects.filter(text="Tormod").exclude(number=20)  # Query operations can be chained as long as we still are using a queryset

another_object = MyModel.objects.get(anothermodel__name="KSG")  # Perform lookups on a related model's fields by using two underscores ( __ )

complex_query_object = MyModel.objects.get(text="KSG", number=10, anothermodel__name="KSG")  # You can search for objects matching multiple fields by separating them with a comma

```

We can also use the ORM to save and delete objects to/from the database. Typical queries look like:

```python
MyModel.objects.create(text="Christian")  # Create a new object

MyModel.objects.filter(text="Tormod).update(text="domroT)  # Update an existing entry from the queryset

MyModel.objects.filter(text="domroT").delete()  # Delete an existing entry

# You can also do these operations on an object instead

new_object = MyModel(text="Christian)
new_object.save()

existing_object = MyModel.objects.get(text="Tormod)
existing_object.text = "domroT
existing_object.save()

new_object.delete()

```


### Views

Django views are used for defining how users should interact with our web application. Views are closesly connected to both *URLs* and *templates* in that a URL _points_ to a view that _renders_ a template.

A view is defined this way:  
```python
from django.shortcuts import render

def my_view(request):
    context = {'key': value}
    return render(request=request, template_name='app/my_template.html', context=context)
```
Here, we use the built-in method `render` to input the data in `context` into our template `my_template.html`, and return it.

The insides of `my_template.html` typically looks like this:
```html
<html>
    <head>
        <meta charset="UTF-8">
        <title>My template</title>
    </head>
    <body>
        The value provided is {{ key }}
    </body>
</html>
```
Here, a _template variable_ is used to input the value provided by specified key from the context upon rendering. This is called by using double curly braces. After calling the above view, the body of the html will read "The value provided is value".

To allow users to connect to this view, we need to map it to a URL. URL configs are specified per app in the file `urls.py`. Such a file typically looks like:
```python
from app.views import my_view
from django.urls import path

urlpatterns = [
    path('my-view/', my_view)
]
```
Here, we use the `path` tool to construct our URL. We are saying that when accessing `domain.com/app/my-view/`, django should call the `my_view` function. 


### Django admin

Django makes it easy to browse the data we have stored by writing _admin panels_. An admin panel is written per app in the file `admin.py`, and typically looks like:
```python
from django.contrib import admin

class MyModelAdmin(admin.ModelAdmin):
	pass

class AnotherModelAdmin(admin.ModelAdmin):
	list_display = ['field1', 'field2']

admin.site.register(MyModel, MyModelAdmin)
admin.site.register(AnotherModel, AnotherModelAdmin)
```

In each class we define what data we want to show in the overview. `pass` means here that we should default to showing all fields. If we want more control over what we are displaying, we can define a `list_display` variable, which inputs a list containing field names.
By clicking on an object in the list, we will enter a new page where are able to view all fields defined in the model.

Finally, we need to add the admin panel to our admin site. This is done by called `admin.site.register()`, where we say what model should correspond with our panel.

The admin site is browsable by accessing https://example.com/admin. In order to access it, you need to log in as a superuser. 

### Migrations

Migrations are a list or chronological files that describe changes done in your models so that the database can keep in sync. The list works as a changelog where you can keep track of what changes has been applied to the database structure, and which have not. The are stored inside the folder `migrations` in each app, and each migration always starts with a number to keep track of the order, and usually ends with a timestamp, e.g. `0002_auto_20180429_1447.py`. You should never alter any migration file after it has been created, unless you _really_ like to debug database related issues.

Most migrations are (luckily) handled automatically for us by django by using the two following commands through `manage.py`:
* `makemigrations`: This should be run whenever you have done any changes to a models.py file, and will create a migrations file containing the changes and any dependencies. Note: It's important that you include this file in your commit when pushing the changes to github.
*  `migrate`: This connects to the database and applies the changes. You normally don't have to run this manually as it is handled for us when we deploy our changes.

Here's an example of both:
```bash
# A change has been made to a models.py file

# Create migrations for all apps with changes
python manage.py makemigrations

# Create migrations for a specific app
python manage.py makemigrations app_name

# A new migration file is created, e.g. 0002_auto_20180429_1447.py

# Apply all migrations to database
python manage.py migrate

# Apply all migrations for a specific app
python manage.py migrate app_name

# Apply a specific migration, e.g. the one we created
python manage.py migrate app_name 0002

# Django should print out a list telling you whether the migration was applied successfully or not
```

### Testing

Testing your code is often regarded as even writing it in the first place. Luckily, django makes it easy to write and run tests as well, so there's no reason not to.

Tests are written per app and placed inside the `tests.py` file. Here, we define _test classes_ that contain separate _test cases_, or simply _tests_. Each test class can also contain a _setup_ function (called `setUp`) that is used to collect common functionality that should be run for each test. Here's an example:

```python
from django.test import TestCase

class TestClass(TestCase):
    def setUp(self):
        self.common_variable = do_something()  # Store the variable in `self` to access it from all tests

    def test_do_something_else(self):  # All tests need to start with the word `test`
        result = check_something(self.common_variable)

        self.assertTrue(result)
```

Tests need to _assert_ something. In the above case, we want to check that `result` evaluates to true. If it does, the test passes. If not, the test fails.

In order to run our tests, we simply run the command `test` using `manage.py`:

```bash
# Run all tests in our application
python manage.py test

# Run all tests for a specific app
python manage.py test app_name
```

Check out the _KIT Soft Skills_ section for conventions on how to write your tests.


### Forms

Sometimes we want users to enter information into our web application, but want to ensure they do it in a secure and controllable way. Forms are used to overcome both these cases. In django, we have access to tools we can use for both creating forms, validating the input data and building the form into our template.

All forms are usually contained in a separate file, `forms.py`, like this:

```python
from django import forms

class Form(forms.Form):
    text = forms.CharField()  # CharField says that `text` should be validated as a string
```

Then, we use this form in our view:

```python
from .forms import Form

def my_form_view(request):
    if request.method == 'POST': 
        form = Form(request.POST)
        if form.is_valid():
            return render(request=request, template_name='app/response_template.html', context=form.cleaned_data)
    else:
        form = Form()
        return render(request=request, template_name='app/request_template.html',  {'form': form})
```

Forms utilize two types of _HTTP methods_, namely GET and POST. GET is usually used for retrieving data, like browing a web page. POST, on the other hand, is usually used for transmitting data, like providing your username and password when logging in somewhere. 
In the above view, we add a conditional so that the same view can be used for both transmitting and retrieving data. When browsing the URL that points to the view, you will use GET, which causes the view to serve you `request_template.html`, which has been rendered with an empty version of our form, like this: 

```html
<form action="/my-form-view/" method="post">
    {{ form }}
    <input type="submit" value="Submit">
</form>
```

While here, we can submit the form, which will call the view again, but this time with POST. The view will access whatever data is transmitted with the request (as retrieved using `request.POST`), and populate our form with it.
To validate the user's input data, we use the form's `is_valid` method, which in this case checks that `text` has been provided as a string. If the data is valid, it will be accesible through the `cleaned_data` attribute in our form. If everything is OK, we render `response_template.html` with the validated data and serve it.

Django forms support many different data types, not just strings, and you can also specify constraints. The full list of field types can be found here: https://docs.djangoproject.com/en/dev/ref/forms/fields/#built-in-field-classes

# Advanced

This section covers more advanced topics in django that you might or might not find useful.

### Signals

Signals are triggers that listen for events and do something when that event occurs. For example, if we want to send en email when we update some object, we can add this operation as a signal. To do this, we must first enable signals for our app. Locate or create the file `apps.py` and make sure it looks like this:

```python
from django.apps import AppConfig

class MyAppConfig(AppConfig):
    name = 'myapp'

    def ready(self):
        import myapp.signals
```

Now we are ready to create our signals, which should be placed inside the file `signals.py`. Each signal is created as a _receiver_ which listens for a specific trigger from a _sender_ object.

```python
from django.db.models.signals import pre_save, post_save
from django.dispatch import receiver

from myapp.models import MyModel, AnotherModel


@receiver(pre_save, sender=MyModel)
def pre_save_signal(instance, **kwargs):
    send_email(subject=instance)
	
@receiver(post_save, sender=AnotherModel)
def post_save_signal(instance, **kwargs):
    send_email(subject=instance)
```

Triggers are typically database changes. In the above example, we have shown the two most common: `pre_save` and `post_save`. The first is triggered just _before_ the object is saved to the database, and the second just _after_ it is saved.  
What this means for the example is that when `MyModel` objects are saved, we will send an email just before the save operation, and when `AnotherModel` objects are saved, we send an email just after.

Please keep in mind that signal code is still run sequentially, so you should not try to use signals to "offload" work that you don't need to be run immediately. If this is your intention, please look into projects like [Celery](http://www.celeryproject.org).


### Advanced Queryset operations 

While querying for objects, you don't have to search for an exact match. Here are some examples of more complex queries:

```python
.filter(value__lt=10)  # Search for objects whose `value` attribute is less than 10

.filter(value__lte=10)  # Search for objects whose `value` attribute is less than or equal to 10

.filter(value__gt=0)  # Search for objects whose `value` attribute is greater than 0

.filter(value__gte=0)  # Search for objects whose `value` attribute is greater than or equal to 0

.filter(value__startswith="Tormod") # Search for objects whose `value` attribute starts with "Tormod" (case sensitive)

.filter(value__istartswith="Tormod") # Search for objects whose `value` attribute starts with "Tormod" (not case sensitive)

.filter(value__endswith="Tormod") # Search for objects whose `value` attribute ends with "Tormod" (case sensitive)

.filter(value__iendswith="Tormod") # Search for objects whose `value` attribute ends with "Tormod" (not case sensitive)

.filter(value__contains="KSG") # Search for objects whose `value` attribute contains "KSG" (case sensitive)

.filter(value__icontains="KSG") # Search for objects whose `value` attribute contains "KSG" (not case sensitive)

# Use Q to "or" and "and" your queries using | and &

from django.db.models import Q

.filter(Q(value=0) | Q(value=10)) # Search for objects whose `value` attribute is either 0 or 10

.filter(Q(value=0) & Q(field="KSG")) # Search for objects whose `value` attribute is 0 and `field` attribute is "KSG"

.filter(Q(value=0) & Q(field="KSG"), name="Tormod") # Q can be combined with normal query commas (which is the same as "and"), but you must always start with Q and end with the commas

# Compare two attributes of the same object by using F

from django.db.models import F

.filter(value=F('field')) # Search for objects whose `value` attribute matches it's `field` attribute
```


### Custom Managers

Previously we have seen how to create querysets by using a model's _manager_, which is called `objects` as default. The manager defines all the functionality we need in order to perform queries, i.e. the `filter` and `get` methods all come from the default manager.

Sometimes it can be useful to create a custom manager for your model, e.g. if we have a specific query that are used multiple places in our code. In this case, we are better off by defining our own manager for this model, and put the query inside there instead. Since we also extend our custom manager with the default manager, we still have access to all existing query functionality.

Custom managers are usually placed inside the file `managers.py`:

```python
from django.db import models

class MyModelManager(models.Manager):
    def common_query_operation(self):
        return self.get_queryset().filter(Q(value=0) & Q(field="KSG"), name="Tormod")
```

Inside the manager class, we define the queries as python functions. In addition, we use the `get_queryset()` method to return the model's queryset; since we are "inside" `objects`, we cannot use `MyModel.objects.all()` like we usually would.

Finally, we need to connect our custom manager with our model:

```python
from myapp.managers import MyModelManager

class MyModel(models.Model):
    ...

    objects = MyModelManager()
```

You can call the custom manager whaterver you want, and you can also define multiple, custom managers for a model. In this case we override the default manager by calling our custom manager `objects` as well.

Now, whenever we need to perform our common query, we can simply run:

```python
MyModel.objects.common_query_operation()
```

We can still perform more queries after calling our custom one:

```python
MyModel.objects.common_query_operation().filter(anothermodel__name="Christian")
```


### Advanced Migration Operations

Here are some migration commands that are nice to know:

```bash
# Show a list of all migrations, and which have been applied
python manage.py showmigrations

# Show a list of all migrations, and which have been applied, for a specific app
python manage.py showmigrations app_name

# Reset migrations for a specific app
python manage.py migrate app_name zero
```

If you find yourself in the situation where the database has been migrated, but your system thinks it hasn't, you can `fake` the migration. This will tell your system that the migration has been applied without connecting to the database at all. Faking is useful when for instance someone else has applied a migration, and your system doesn't know about it. However, be very careful when using this command, as you are saying that your local migration history contains all changes; if it doesn't, you will receive errors when trying to perform subsequent migration operations.  
To fake a migration, run the following:

```
python manage.py migrate app_name 0008 --fake
```

***


Learn more:
* [Go through the django tutorial to get a good overview of how django works](https://docs.djangoproject.com/en/dev/intro/tutorial01/)
* [If you have trouble understanding how models work](https://arevej.me/django-models/)
* [Official django documentation](https://docs.djangoproject.com/en/dev/)
* [More in-depth article on migrations and how to solve common problems](https://medium.com/algotech-solutions/django-migrations-and-how-to-manage-conflicts-c49a4fe6382b)