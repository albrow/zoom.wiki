Under the Hood
--------------

This wiki page describes how Zoom works under the hood. In particular, it describes what commands Zoom sends to Redis when you call Save, Find, etc. and how indexes and queries work.

### Save

When you call Save, a few things happen:

First, if the model does not have an id, Zoom randomly generates one and assigns it via the SetId method. The id is [generated here](https://github.com/albrow/zoom/blob/v0.9.0/util.go#L229) and consists of the current unix time with millisecond precision (encoded in base-36) and a randomly generated string that is 16 characters long.  

Second, the exported fields in the struct are converted to a form Redis can understand, namely they are all converted to a slice of bytes. Primitive fields (string, int, uint, float64, etc) are converted via the [redis driver](https://github.com/garyburd/redigo). Non-nil pointer fields are dereferenced and their underlying values are stored. Nil pointer fields are stored as "NULL". All other fields are converted to binary encoding via the [gob package](https://golang.org/pkg/encoding/gob/). The conversion [occurs here](https://github.com/albrow/zoom/blob/v0.9.0/model.go#L312). Once all the fields are converted, they are stored in Redis hash via the HMSET command. The key used for the model hash is exposed via the [ModelKey method](http://godoc.org/github.com/albrow/zoom#ModelType.ModelKey).

Third, the model id is added to a set of all models for a specific type via the SADD command. The key used for all the model ids is exposed via the [AllIndexKey method](http://godoc.org/github.com/albrow/zoom#ModelType.AllIndexKey). This set is used for the FindAll method as well as a starting point for unordered queries.

Fourth, any indexed fields identified by the struct tag `zoom:"index"` will be indexed and stored in a sorted set. The key used for the sorted set for each field index is exposed via the [FieldIndexKey method](http://godoc.org/github.com/albrow/zoom#ModelType.FieldIndexKey). See below for more information about how indexes work.

Here is a more concrete example. Let's say you have a Person type:

``` go
type Person struct {
    Name string
    Age  int     `zoom:"index"`
    zoom.DefaultData
}
```

And you create and save a new person like so:

``` go
person := &Person{
    Name: "Bob",
    Age: 27,
}
if err := zoom.Save(person); err != nil {
    // handle err
}
```

When you call Save, a random id will be generated for the model. For the sake of simplicity let's say the id that was generated was "foo". Here are the Redis commands that will be run:

``` bash
# Add the fields to the main model hash
HMSET Person:foo Name Bob Age 27
# Add the model id to the set of all person ids
SADD Person:all foo
# Index the Age field in a sorted set
ZADD Person:Age 27 foo
```

### Find

You might be able to guess how find works based on the description of Save. Find simply gets all the fields from the hash in Redis and scans them into a model type. As a more concrete example, the following code:

``` go
p := &Person{}
if err := Persons.Find("foo", p); err != nil {
    // handle error
}
```

Will result in the following Redis command:

``` bash
HMGET Person:foo Name Age
```

Then Zoom will simply convert the reply from Redis back into the types of the original fields and set the field values using reflection.

### Delete

Again, the inner-workings of Delete might be obvious if you understand Save. The following happens when you delete a model:

1. The main hash for the model is deleted with the DEL command.
2. The model is removed from the set of all model ids for a specific type.
3. The model is removed from any field indexes.

So if you run the following code:

``` go
if _, err := Persons.Delete("foo"); err != nil {
    // handle error
}
```

Here are the Redis commands that will be executed:

``` bash
DEL Person:foo
SREM Person:all foo
ZREM Person:Age foo
```