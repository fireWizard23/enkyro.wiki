# Getting Started with **Enkyro**

To get started, install it using npm
```
npm install enkyro
````

>You will need to install express to use this package, as it is an expressjs middleware validator.

## Code Example

The code below will validate a `username` property on the request body using the `validator` function property.
```typescript
import express from 'express';
import { validateRequestBody } from 'enkyro';

const app = express();

app.use(express.json()); // Make sure to initialize req.body! Since it will throw an error!

app.post("/", validateRequestBody([
    {
        key: "username",
        validator: (username: string) => {
            if(test.length < 5) {return false;}
            return true; 
        }
    }
]),(req, res) => {
   res.send("You are successful!");
});


app.listen(3000, () => console.log("Listening to port 3000!");

```

***

## Validator Property

The `validator` a function/s property used to validate the value of the `key` property in request body.

### Validators Class
The `Validators` class is a container for basic validation.
```typescript
app.post("/", validateRequestBody([
    {
        key: "username",
        validator: Validators.rangeChar(6, 21),
    }
]), (req, res) => {
    res.send(/my html/);
});
```

### Multiple Validators
The `validator` property also supports an **Array** of validators. This can be used to clean up a custom validator.

```typescript
interface UserCredentials {
   username: string;
   password: string;
}

app.post("/login", validateRequestBody([
    {
        key: "user",
        validator: [Validators.notNull, (userCredentials: UserCredentials) => {
            
            if(userCredentials.username == null || userCredentials.password == null) {return false;} 
        }],
    }
]), (req, res) => {
    // Login the user.
});
```



***

## Custom responses

By default, `validateRequestBody` will send a status of **400** and a text saying **`{key} is invalid.`**. To customize this, you can use the `response` property.

### Custom Response Options
Custom response options have two properties:
* message 
* statusCode - defaults to 400

```typescript
import {validateRequestBody, Validators} from 'enkyro';

app.post("/", validateRequestBody([
    {
        key: "username",
        validator: Validators.rangeChar(6, 21),
        response: {
            message: "Invalid Username. Username length must be between 6-20 characters only.",
            statusCode: 400
        }
    }
]), (req, res) => {
    res.send(/my html/);
});
```

### Custom Response Function
The `response` property also accepts a function that will receive a `Response` parameter.

```typescript
app.get("/", validateRequestBody([
    {
       key: "username",
       validator: Validators.rangeChar(6, 13),
       response: (res) => {
          return res.status(300).json({
              success: false,
              message: "Username must be between 6-12 characters."
          }); // Returns the Response to discourage parameterless response callbacks.
       }
    }
]),(req, res) => {
    res.send(/my html/);
});
```





