# Beginner

Representational State Transfer (REST) is a web architecture that defines how to interact with content on the web. When you typically browse the web through a browser, you access a URL and retrieve a HTML file in return. With REST, you also access a URL, but can do so using a set of _operations_, e.g. that we want to create an object, update it, etc. Furthermore, data sent between you and the server is sent in a raw format, e.g. JSON.

By creating a set of URLs supporting certain REST operations (called _endpoints_, shortened as EP), we have effectively created an _application programming interface_, or API for short.

Django does not support REST out of the box. However, we can use a popular plugin for this purpose: Django REST Framework (DRF). DRF provides 2 main additions to django:
1) Make django views REST compatible  
&rarr; We can use the views.py file to define our REST operations, how we should process the data, and how to return it.
2) Add support for _serializing_ and _deserializing data_  
&rarr; In order to make the JSON data received on the server usable in django, we need to convert it into python datatypes. For this purpose, we use a _deserializer_. For the opposite direction, when we want to return data to the user in JSON, we use a _serializer_. DRF allows us to define deserializers and serializers that can be used in our views.

# Intermediate

# Advanced