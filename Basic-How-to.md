Okay you may now ask yourself: but how am I supposed to develop anything? Whats the procedure?

First and foremost we have to keep in mind the typical MVC-architecture that's currently implemented in the project :

One can break it down in the following steps: 
1) create your view aka the page thats gonna be displayed to the user 
2) create a model for the entity you are gonna manipulate 
3) create a controller that's gonna orchestrate interactions between the route being hit, data being queried and the view being sent back to the user. 
4) create a view thats gonna hit straight on one of your controller's method.

Ofc each step is iterative, you prolly gonna develop a small chunk of the view first, try to access it already by hitting it via its route and see how it goes and from there increment all the features you want to implement. 

