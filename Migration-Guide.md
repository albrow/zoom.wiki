Migration Guide
---------------

This wiki page will guide you through the process of migrating between different versions of Zoom. Not all versions will come with a new guide, only those that break backwards compatibility in a non-trivial way. Zoom uses semantic versioning, but as of now has not yet it version 1.0, so there are no backwards compatibility promises. After Zoom hits version 1.0, backwards compatibility will not be broken between minor releases.

### Version 0.9.0

Zoom version 0.9.0 introduces some major breaking changes. The main reason for these changes is improving and simplifying syntax, but there have also been some breaking changes that fix bugs, especially changes around string indexes. Here is an overview of them:

1. Relationship support has been removed.
2. Registering a Model now returns a *ModelType which you must assign to a variable.
3. All the basic operations (Save, FindById, Delete, etc.) have been refactored and are now methods on *ModelType. Some have also been renamed.
4. Query constructors are now a method on *ModelType.
5. Values of indexed string fields must not contain the DEL or NULL ASCII characters.
6. The Configuration struct now has a Password field, which replaces the old way of specifying a password with a special url.
7. Transactions are exported and replace functionality of the old MSave and MFindById functions.

#### Relationship Support

Relationship support has been completely removed in 0.9.0. However, in its stead Transactions are now exported. It is possible to use Transactions to cover a lot of the same functionality and build relationships for yourself. The old implementation was buggy, but handling relationships manually helps remove the bugs and the leaky abstraction layer. Note that in the near future, Zoom will offer callback functions such as BeforeSave and AfterFind which will make it even easier to manage relationships on your own. If relationships are important to your application, it might be best to wait for callback support before migrating.

Here's an example of how you might manage relationships using a Transaction. Say you have a Person model and a Person can own a pet:

``` go
type Person struct {
    Name  string
    PetId string
    Pet   *Pet `redis:"-"` // Tell Zoom not to store this field in Redis. We'll handle it manually.
    zoom.DefaultData
}

type Pet struct {
    Name       string
    AnimalType string
    zoom.DefaultData
}
```

Now we can define a SavePersonWithPet function which will preserve the relationship. Since we'll be sending Redis commands manually, we'll need to install the [Redis driver](https://github.com/garyburd/redigo) that zoom uses and import it with `import "github.com/garyburd/redigo"`. The package name for the driver is "redis".

``` go
func SavePersonWithPet (person *Person) error {
    t := zoom.NewTransaction()
    if person.Pet != nil {
        // Save the pet model and update the PetId field
        t.Save(Pets, person.Pet)
        person.PetId = person.Pet.Id()
    }
    t.Save(Persons, person)
    // Execute the transaction to make all the saves atomically
    if err := t.Exec(); err != nil {
        return err
    }
    return nil
}
```

Now we'll need to write a corresponding function for finding a Person and their Pet (if any). In this example, we're going to sacrifice atomicity for the simplicity that comes with writing the relationship code in go. If you wanted to preserve atomicity, you would need to write a lua script and execute the script as part of a transaction. Future versions of Zoom might make writing custom lua scripts easier so if atomicity is important for your use case, you might want to wait to migrate.

``` go
func FindPersonWithPet (id string, person *Person) error {
    if err := Persons.Find(id, person); err != nil {
        return err
    }
    if person.PetId != "" {
        // Find the corresponding Pet model and scan its values into person.Pet
        if err := Pets.Find(person.PetId, person.Pet); err != nil {
            return err
        }
    }
    return nil
}
```

Now we have everything we need to keep track of the Person -> Pet relationship. For one-to-many or many-to-many relationships, you would need to use a slice of strings called PetIds instead of just a single string for the PetId. Zoom is perfectly capable of saving a slice of strings as a field inside a struct, so all you have to do is iterate through those ids and find the corresponding models (it's best to do it in a single transaction).

