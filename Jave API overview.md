## Defining a Data Model

Realm data models are defined by implementing a traditional Java Bean (http://en.wikipedia.org/wiki/Java_Bean)

```java
public class User {
    // Properties
    private int id;
    private String name;
    private String email;

    // Getters and Setters
    public int getId() {
        return id;
    }

    public void setId(int id) {
        this.id = id;
    }

    public String getName() {
        return name;
    }

    public void setName(String name) {
        this.name = name;
    }

    public String getEmail() {
        return email;
    }

    public void setEmail(String email) {
        this.email = email;
    }
}
```

These objects should be instantiated from the Realm using the `create()` method

## Instantiating a Realm

To get started with realm we create a new instance of a Realm

```java
Realm realm = new Realm(context);
```

## Adding Objects

To add a new object to the Realm, we instantiate it through the Realm

```java
User user = realm.create(User.class);
```

This gives us a new User instance, which we can populate with data

```java
user.setId(0);
user.setName("John");
user.setEmail("john@corporation.com");
```

### Alternative way of adding objects

An alternative to this would be to add an already existing object to the Realm

```java
User user = new User();
user.setId(0);
user.setName("John");
user.setEmail("john@corporation.com");

user = realm.add(user);
```

## Transactions
All write operations must be wrapped in write transactions to work

```java
try {
    realm.beginWrite();

    //... do writes here ...

    realm.commit();
} catch(Throwable t) {
    realm.rollback();
}
```

## Querying

A benefit to using Realm is that you get access to a fast query interface

To find all users named "John" you would write

```java
RealmList<User> result = realm.where(User.class).equalTo("name", "John").findAll();
```

This gives you a new RealmList, of users with the name John

## Iterating through Objects

To make a run through all objects in a RealmList you can use a traditional for loop

```java
for (int i = 0; i < result.size(); i++) {
    User u = result.get(i);
    //... do something with the object ...
}
```

Or you can take advantage of Iterable

```java
for (User u : result) {
    //... do something with the object ...
}
```

## TODO

* Data models with LinkLists
* Notifications

----

# Discussion