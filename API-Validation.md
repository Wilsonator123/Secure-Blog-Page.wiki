# API VALIDATION 

[jumo to tl;dr](#tldr)
------

## POV: Our server
https://github.com/Wilsonator123/DSS/assets/106590637/025dedd3-3974-48cb-915b-55fed7cbc99c


## POV: HTTP requests before we added validation

https://github.com/Wilsonator123/DSS/assets/106590637/7fdee42b-444e-4a2d-8181-7df518c516c8

## Enough of the memes its time to lock in! 

https://github.com/Wilsonator123/DSS/assets/106590637/59311e5e-7cb0-4cc3-9895-aa89aace61f5

---------

### Welcome [`express-validator`](https://express-validator.github.io/docs/category/guides)

We are using express validator within the routes themselves.  
We will use this library to validate the requests by checking if the required values are there.

#### Allow me to show you an example

Assume we have a base get route 

![image](https://github.com/Wilsonator123/DSS/assets/106590637/1ec4a263-4c98-4a49-8b59-9e35ac25a709)

Wow impressive stuff! But what happens if there isn't query param named `name`?  
This is where `express-validator` comes into play. Its an additional layer of security  
We can set what data we expect to see, what types it should be and more!

![image](https://github.com/Wilsonator123/DSS/assets/106590637/939ac0b1-d500-4cdc-afa7-5b4ee0015767)


Wow impressive stuff! We now have a check for whether the param query is there!  
Lets break down the code!  
1. We added the `query('name')` tag which looks at the query params for name
2. We use the validator `.notEmpty()` which checks that name exists
3. We have a custom message using `.withMessage()`
4. After the validation we continue as normal with the route 
5. Take note of the `const errors = validationResult(req);` this is the code that actually checks the values are corrcet  
**It is important to note that without `validationResults()` there will be no checks**  
6. We can now tell if the requirements are met and reject or continue the function

Lets look at the API responses now!  
> #### Without the name query param  
![image](https://github.com/Wilsonator123/DSS/assets/106590637/785e5afa-fe05-4da2-82a8-674c5a651b2d)

> #### With the name query param  
![image](https://github.com/Wilsonator123/DSS/assets/106590637/bef5df7a-770e-42dd-92ba-3337cd89f4ce)

-----

We can take this further by having chains of validation  
![image](https://github.com/Wilsonator123/DSS/assets/106590637/09d09b8e-b745-407c-9417-6472631c7943)

This example shows multiple validation checks.
One feature of `express-validator` is that is will check all the requirements before returning.  
This means we can return multiple errors (show below)  
![image](https://github.com/Wilsonator123/DSS/assets/106590637/940e78b5-d705-40c4-840b-e5857722338e)


#### We can further improve the code by simplifying the output.  
![image](https://github.com/Wilsonator123/DSS/assets/106590637/92ac4622-dc76-4c49-8be0-cefd093ab2b6)

Now the response only contains the error message 

![image](https://github.com/Wilsonator123/DSS/assets/106590637/d1d8ad79-22fa-46fb-992b-cf486ab6b5c6)

--------

# tl;dr 

- We need to use `express-validator` on every HTTP request
- We may need multiple validations on one request
- There are lots of pre-defined validators (e.g. .isString(), isEmpty()) but we can also use custom validators if needed
- You should add validation when you make the route (its not a seperate ticket) and test with postman
- Errors should be correctly handled with correct error messages 


