## Setting up the database

We will use `MongoDB` as the database. To spin up a new mongo container with docker:

```bash
# Pull the mongo image first
$ docker pull mongo

# Create a new instance of the mongo docker container with the name mongo-openid
$ docker run -p 27017:27017 --name mongo-openid -d mongo

# To get your local ipaddress
$ ipconfig getifaddr en0

# Ensure you change the ipaddress to the following format:
# mgo.dial(YOUR_IP_ADDRESS:27017)
```

## Running the database

You don't need to repeat the step above once the image is created. You just need to start/stop the container:

```bash
$ docker start mongo-openid
$ docker stop mongo-openid
```

A better way is to mount the container volume locally, else all the data will be gone once you delete the image. But for this project, it's intentional not to mount it as we want to test the application against the empty state (and hence it is easier to do so by removing the container with the persistent data).

## Code structure

The `db.go` file contains the code for connecting and initialising the database. We only need to do it once and pass down the database context through dependency injection (DI). 

```golang
// db.go
// Bad
var db *mgo.Database

// Good
type Database struct {
  db *mgo.Database
}
```

While it is not a bad practice to use a global `db` variable, we will avoid it and place it in a struct instead. This makes it easier to swap the database instead as the database context is encapsulate in the struct. Hence, any future modification only involves changing the implementation in the `db.go` rather than the whole application itself. 

This example shows a global variable defined for mongodb:
```golang
import "gopkg.in/mgo.v2"
var db *sql.DB
```
Changing this to postgres forces us to change the type for the db:
```golang
import (
  "database/sql"
  _ "github.com/lib/pq"
)
var db *sql.DB
```

And for all the files that requires the `db` context, we need to manually import the package:

```golang
import (
  "database/sql"
  _ "github.com/lib/pq"
)
func UseDatabase(db *sql.DB) {}
```

When we define it in the struct, we just need to import the package we created:

```golang
// db.go
type Database struct {
  ref *sql.DB
} 
```

And when importing it in another file:
```golang
import "github.com/alextanhongpin/go-openid/db.go"

func UseDatabase(db *app.Database) {
  // Do something with db.ref
}
```
Even when we change our database, it will not make any modification to the code in other files.


## bson

When defining a struct, ensure you have both the `json` and `bson` tags. The importance is illustrated below:

```golang
type Person struct {
  FullName string `json:"full_name"`
  ID bson.ObjectID  `json:"id" bson:"_id,omitempty"`
}

// When you try to find the person by full_name
var person Person
err := c.Find(bson.M{"full_name": "john doe"}).One(&person)

// It will not work because the bson is not specified for the field FullName
// And hence mgo will automatically lowercase your fields
err := c.Find(bson.M{"fullname": "john doe"}).One(&person)
```
