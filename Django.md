# Beginner

Django is a piece of server-side software that allows us to create web applications. It's a framework that is written in Python, which means we can use both normal python and custom made django functions. 

Using django, it's easy to make our application accessible from the web. It also acts as an intermediary between the application and our database, which allows our application to access and store user data.

There are three important concepts in django:
1) **Models:** What specific data we want to store in our database
2) **Views:** How we want users to interact with our application
3) **Templates:** How the web application should look like in the browser

To create a web application using django, we start with a folder called the _project_. Inside this, we create various folders called _apps_, which are modules that concern different parts of our application. One of the apps will always be called the same as the project; this is the "project app" where settings and common functionality is stored. 

Inside each app we define the logic for the three concepts mentioned previously: Logic for the models and views  are contained inside their own python file, usually called `models.py` and `views.py`, respectively. Templates are created as html files, and stored in a common folder called `templates/<app_name>/`. A typical django project, like ksg-nett, will thus look like this:

```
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
```
(Note that all folders inside our project need to contain an empty python file named `__init__.py`)



# Intermediate


# Advanced


***


Learn more:
* [Go through the django tutorial to get a good overview of how django works](https://docs.djangoproject.com/en/dev/intro/tutorial01/)
* [If you have trouble understanding how models work](https://arevej.me/django-models/)
* [Official django documentation](https://docs.djangoproject.com/en/dev/)