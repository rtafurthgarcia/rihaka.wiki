# Architecture
Okay you may now ask yourself: but how am I supposed to develop anything? Whats the procedure?

First and foremost your have to understand the typical MVC-architecture that's currently implemented in the project. In the following diagram you will get to explore the life of a request `GET: /user/rihaka` through the app and the implication and interaction it has between all the project's components. 

![MVC Architecture](https://i.imgur.com/QDcfEGg.jpg)

1) You will access the project by hitting an url such as `localhost:8082/user/rihaka`.
2) First the web server runs [index.php](https://github.com/rtafurthgarcia/rihaka/blob/main/public/index.php) for each requests. This one file puts all libraries together and configures the slim framework that orchestrates all components mentioned in the picture right above. Once its done, it runs [router.php](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Core/Router.php) and forward your browser's request. 
3) This [router.php](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Core/Router.php) will then execute the controller linked to the 'path' your browser requested. For example GET: /user/ricardo will match `get('/user/{username}'` and run a specific method on your controller such as `, UserController::class . ':userAccount');` like the one you find on line 18 of this same [router.php](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Core/Router.php).
4) Afterwards, the method `userAccount()` in [UserController.php](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Controllers/UserController.php) will be called with different parameters. `$request` is the request that has been forwarded. It is, as far as I know, immutable, so you cant modify it and you have no reason to.  `$response` is the response you gonna send back to the browser. You can modify it as you see fit. You can change its return code (200 if all is well, 500 if a critical error occurred server-side, 401 if a unauthentificated user seeks to access ressources it shouldnt, and more), change its headers and return a body. 
5) But before returning anything, you will use arguments passed as `$args` to interrogate your database through your model, like what you may see with `            $user->getByUsername($args['username'])`. `$user` is nothing more than an instance of your [user model User.php](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Models/User.php).
6) Now that you have done all the data processing you needed, you will typically return to the webbrowser a view you rendered [such as this one](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Views/UserAccount.php). By render I mean simply reading the PHP file and interpreting its PHP code as to modify dynamically its HTML content. 

Also keep in mind that the controller is basically the "brain" of your architecture; it receives requests from the browser through routes, from those requests and their parameters, will gather the necessary data from the database through the model and use those data in the view, which is basically the HTML page you gonna return to your client. 

# How to create a whole new functioning page
Now lets say you want to create a brand new page, lets say a list of contributions page.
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
Its based on the [Active Record software pattern](https://blog.savetchuk.com/overview-of-the-active-record-pattern). In a nutshell, one object represents a database record. Each time you modify its attributes, in order for the modification to be applied, you'll have to call save() -> this one in turn will either insert or update the record behind it whenever _primaryKey is set, and delete() will delete it if necessary. 
Each time you instantiate a new object from your model, unless you download your record via a get() method, it will assume its a brand new object that shall become a new record in your database. 

The PDOconnection is your connection to the database. You will execute sql queries through it and it will give you back the rows. 

# Step by step explanations
## 1. Create your view aka a brand new page
In the [Views directory](https://github.com/rtafurthgarcia/rihaka/tree/main/app/Views), create a new PHP file. This new file is gonna contain all your HTML code that you may dynamically tweak with PHP. Don't worry about the headers, the footers and the `<head>` section because your file is gonna automatically inherit all of them. You may find them in the [Base directory als in Views](https://github.com/rtafurthgarcia/rihaka/tree/main/app/Views/Base). 

Ofc you may also want to tweak the css or js if what bootstrap offers isnt sufficient. You will find all those stylesheets and js files under [Public directory](https://github.com/rtafurthgarcia/rihaka/tree/main/public)

## 2. Create the model 
In the [Models directory](https://github.com/rtafurthgarcia/rihaka/tree/main/app/Models), create a new class extending (your so-called abstract model  in AbstractModel.php)[https://github.com/rtafurthgarcia/rihaka/blob/main/app/Core/AbstractModel.php]. You can take example in the other already existing models. It has to implement its own save() and delete() methods and ofc you will add all your entity's attributes as member variables. 

## 3. Create the controller 
In the [Controllers directory](https://github.com/rtafurthgarcia/rihaka/tree/main/app/Controllers), create a new class based on (this one )[https://github.com/rtafurthgarcia/rihaka/blob/main/app/Controllers/UserController.php]. Each function has its own route with a method (GET, PUT, DELETE, POST, etc.). `__constructor()` just defines the template directory and, well ofc, the template your view is gonna inherit from.

## 4. Add the route 
In the [Router.php file](https://github.com/rtafurthgarcia/rihaka/blob/main/app/Core/Router.php), add a new key as your "path" and the value as your method in your controller. As you may have noticed, the `get` in ` $app->get('/user/{username}', UserController::class . ':userAccount');` is just the HTTP method found in the first line of your request. It can be `GET`, `PUT`, `DELETE`, `POST` and many more as (seen here)[https://developer.mozilla.org/en-US/docs/Web/HTTP/Methods]. You may use the same 'path' as long as you vary its methods and parameters. We may have to use (route groups)[https://www.slimframework.com/docs/v2/routing/groups.html] as to avoid repeating ourselves. 

And voilà, now you gotta increment the modifications and see how it goes. Its all very empirical. 

If you have questions regarding the slim framework, you will find everything (here)[https://www.slimframework.com/docs/v4/] ofc. Or just ask me lol. 
## 5. Hit the route and debug
Run the project with `F5`, open your browser (if it doesnt open magically all by itself) and enter your route such as `http://localhost:8082/user/rihaka`. Use VScode's assistance as much as you can for the debugging and stuff. Its much easier than figuring out what the 500 error page says. 
