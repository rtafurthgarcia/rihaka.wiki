# Architecture
Okay you may now ask yourself: but how am I supposed to develop anything? Whats the procedure?

First and foremost your have to understand the typical MVC-architecture that's currently implemented in the project :

![MVC Architecture](https://i.imgur.com/QDcfEGg.jpg)
The controller is basically the "brain" of your architecture; it receives requests from the browser through routes, from those requests and their parameters, will gather the necessary data from the database through the model and use those data in the view, which is basically the html page you gonna return to your client. 

# Process overview
Now lets say you want to create a brand new page, lets say the about page.
One can break the whole process down in the following steps: 
1) create your view aka the page thats gonna be displayed to the user.
2) create a model for the entity you are gonna manipulate.
3) create a controller that's gonna orchestrate interactions between the route being hit, data being queried and the view being sent back to the user. 
4) create a view thats gonna hit straight on one of your controller's method.

Ofc each step is iterative, you prolly gonna develop a small chunk of the view first, try to access it already by hitting it via its route and see how it goes and from there increment all the features you want to implement. 

# Model
the abstract model I used is fairly simple: 
```
┌─────────────────────────┐
│AbstractModel            │
├─────────────────────────┤
│-_primaryKey: int        │
│-_connection: PDOconnection
├─────────────────────────┐
│+__constructor(): void   │
│+save(): void            │
│+delete(): void          │
│                         │
└─────────────────────────┘
```
The model you will create has to inherit this one abstract model. 
Its based on the Active Record software pattern. In a nutshell, one object represents a database record. Each time you modify its attributes, in order for the modification to be applied, you'll have to call save() -> this one in turn will either insert or update the record behind it whenever _primaryKey is set, and delete() will delete it if necessary. 
Each time you instantiate a new object from your model, if you get its attributes through a pk or whatever, it will assume its a brand new object that shall become a new record in your database. 
You can read more online about it anyway. 

The PDOconnection is basically your connection to the database. You will execute sql queries through it and it will give you back the rows. 

# Step by step explanations

