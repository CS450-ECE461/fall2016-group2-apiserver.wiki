# Blueprint.js
The Blueprint Framework follows the MVC approach to writing web applications. As stated in class there are a few important objects within Blueprint: Routers, Controllers, Models and a few others that we won't need immediately.

## Models
Models represent the individual entities that will exist within your application, for example a User.  These models as of now are declared using Mongoose.js, a Node.js module used for interacting directly with a MongoDB database.

Example:
```
var mongodb = require ('@onehilltech/blueprint-mongodb')
  ;

var schema = new mongodb.Schema({
  first_name: {type: String, required: true, trim: true, default: 'New'},
  last_name: {type: String, required: true, trim: true, default: 'User'},
});

const COLLECTION_NAME = 'user';
module.exports = exports = mongodb.model (COLLECTION_NAME, schema);
```

With this created, in another file where you wish to create a User entry in the database:
```
// imports the User Model into the file
var User = require ('./models/User');

// create an instance of a User with the given information
var user = new User({
  first_name: 'Danny',
  last_name: 'Peck'
});

// save the user into a database collection named 'users'
// Note: the function is a callback
user.save(function (err, user) {
  if (err) {
    return winston.error('error creating user');
  }

  winston.info('successfully created user');
});
```

For more information on how to use Mongoose.js, see [Mongoose.js](http://mongoosejs.com/docs/guide.html)

## Controllers
Controllers are the component that actually handle incoming requests. The Controller will directly work with the Models to perform a particular task.  For example, say the application receives a request to retrieve a particular user. You would implement a method on the Controller that uses the User Model to perform the query and then return it to the client.
```
var blueprint = require ('@onehilltech/blueprint')
  , User = require ('../models/User')
  ;

function UserController () {
  /** 
   * the function.call is used as a way to chain constructors
   * because we want UserController to inherit from BaseController
   * this simulates the calling of parent constructors
   */
  blueprint.BaseController.call (this);
}

/**
 * the controller function is a helper method to define different controllers.
 * This method ensures the controller is an instance of BaseController.
 */
blueprint.controller (UserController, ResourceController);

UserController.prototype.getUser = function (req, res) {
  User.findOne({first_name: 'Danny'}, function(err, user) {
    if (err) {
      winston.error('failed to retrieve user');
    }

    // return the user to the client
    res.status(200).json(user);
  });
}


module.exports = exports = UserController;
```

Now luckily, Blueprint already provides a subclass of Controller called ResourceController which provides out of the box GET, POST, PUT, and DELETE for you.  So instead of writing each of those methods yourself you could say something along the lines of:

```
var blueprint = require ('@onehilltech/blueprint')
  , mongodb = require ('@onehilltech/blueprint-mongodb')
  , ResourceController = mongodb.ResourceController

var User = require ('../models/User')
  ;

// this code effectively subclasses ResourceController with the specific information below
function UserController () {
  ResourceController.call (this, {name: 'user', model: User});
}

blueprint.controller (UserController, ResourceController);

module.exports = exports = UserController;
```
This will provide all of the different requests under these routes:

| type   |     route      | method |
|--------|----------------|--------|
| POST   | /users         | create |
| GET    | /users         | getAll |
| GET    | /users/:userId | getOne |
| PUT    | /users/:userId | update |
| DELETE | /users/:userId | delete |

There is also support for giving these methods functions to run before the actual methods are run, for example, checking to see if a username is already taken:

```
var blueprint = require ('@onehilltech/blueprint')
  , mongodb = require ('@onehilltech/blueprint-mongodb')
  , ResourceController = mongodb.ResourceController

var User = require ('../models/User')
  ;

// this code effectively subclasses ResourceController with the specific information below
function UserController () {
  ResourceController.call (this, {name: 'user', model: User});
}

blueprint.controller (UserController, ResourceController);

UserController.prototype.create = function () {
  var opts = {
    on: {
      preCreate: function (req, doc, callback) {
        User.findOne ({ username: req.body.username }, function (err, user) {
          if (err) { return callack (err); }

          if (user) {
            return callback (new Error ('user already exists'), doc);
          } else {
            return callback (null, doc);
          }
        });
      }
    }
  };

  return mongodb.ResourceController.prototype.create.call (this, opts);
};

module.exports = exports = UserController;
```

Now how do these incoming requests actually get sent to the right controller method?  That is where Routers come into play.

## Routers
A router is the component that defines what endpoints (routes) exist within the api and redirects those incoming request to a function defined in a controller that will handle that request. So if we continue with our example of Users, we would create a UserRouter which would handle all request to the route ```/users```.

For example:
```
// UserRouter
module.exports = exports = {
  '/users' : {
    post   : { action : 'UserController@addUser' },
    get    : { action : 'UserController@getUsers' },

    // You can even nest the routes, so this qualifies as /users/:userId
    '/:userId': {
      get    : { action : 'UserController@getUser' },
      put    : { action : 'UserController@updateUser' },
      delete : { action : 'UserController@deleteUser' },
    }
};
```
This does exactly what you imagine it does, if a GET request comes in under the route /users.  It will redirect that request to the method getUsers defined in the UserController.

Once again, Blueprint provides you with the ResourceController which allows you to not have to do all of this by hand.  To define a UserRouter that will work with a ResourceController it would look something like this:

```
// UserRouter
module.exports = exports = {
  '/users' : {
    resource: {
      // this associates the UserController (a ResourceController) to
      // the route /users
      controller: 'UserController',

      // it also allows you to blacklist paticular request types
      deny: ['update', 'delete']

      // you can also whitelist via allow: ['getAll', 'get']
    }
  }
};
```

## Requests
The format of requests which send data have to match a specified standard, here is an example:
```
POST /users
{
   "User": {
      "first_name": "Danny",
      "last_name": "Peck"
   }
}

response:
[
    {
       "_id": "581383291e2ec40a94b1f5a3",
       "first_name": "Danny",
       "last_name": "Peck"
    }
]
```

So the total workflow looks like this: 
```GET /users -> UserRouter -> UserController@getUsers -> UserModel -> MongoDB```

Created by Danny Peck, 10/26/16