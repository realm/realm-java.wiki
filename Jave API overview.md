## Defining a Data Model

Realm data models are defined by implementing a traditional Java Bean (http://en.wikipedia.org/wiki/Java_Bean)

```java
@RealmClass
public class User extends RealmObject {
    // Properties
    private String          name;
    private int             age;
    private String          email;
    private User            boss;
    private RealmList<User> friends;

    // Getters and Setters
    public String getName() { return name; }
    public void   setName(String name) { this.name = name; }
    public int    getAge(int age) { return age; }
    public void   setAge(int age) { this.age = age; }
    public String getEmail() { return email; }
    public void   setEmail(String email) { this.email = email; }
    public User   getBoss() { return boss; }
    public void   setBoss(Boss boss) { this.boss = boss; }
    public RealmList<User> getFriends() { return friends; }
    public void   setFriends(RealmList<User> friends) { this.friends = friends; }
}
```

The @RealmClass annotation associates the class with an auto generated proxy class, which is used by the Realm to access the core database.

Realm backed objects must be instantiated from the Realm using the `create()` method

## Instantiating a Realm

To get started with realm we create a new instance of a Realm (filename `default.realm`):

```java
Realm realm = new Realm(this.getFilesDir());
```

Or specify a particular Realm:

```java
Realm realm = new Realm(this.getFilesDir(), "allmymovies.realm");
```


## Transactions
Read operations are implicit, but  all write operations must be wrapped in write transactions to work

```java
try {
    realm.beginWrite();

    //... do writes here ...

    realm.commit();
} catch(Throwable t) {
    throw t.printStackTrace();
}
```

## Adding Objects

To add a new object to the Realm, it must be instantiated through the Realm

```java
User user = realm.create(User.class);
```

This gives us a new User instance, which we can populate with data

```java
user.setName("John");
user.setEmail("john@corporation.com");
```

### Alternative way of adding objects

An alternative to this would be to add an already existing object to the Realm

```java
User user = new User();
user.setName("John");
user.setEmail("john@corporation.com");
user = realm.add(user);
```

Please note that the original user object is cloned during add, and it is therefore mandatory to reassign the user object after adding it to the Realm. 

## Querying

A benefit to using Realm is that you get access to a fast query interface

To find all users named "John" you would write

```java
RealmList<User> result = realm.where(User.class).equalTo("name", "John").findAll();
```

This gives you a new `RealmList`, of users with the name John. Objects are not copied - we have a reference only.

A more complex query

```java
RealmList<User> result = realm.where(User.class).greaterThan("age", 10).equalTo("name", "John").findAll();
```

A `RealmList` has also various aggregation methods:

```java
double average = result.average("age");
double sum     = result.sum("age");
```

and you can sort a list and get a new list:

```java
RealmList<User> sortedUsers = result.sort("name");
```
or even remove all objects found:

```java
result.clear();
```

Nested queries

```java
RealmList<User> teenagers = Realm.where(User.class).between("age", 13, 20).findAll();
RealmList<User> johns = teenagers.where().equalTo("name", "John").findAll();
```

## Iterating through Objects

To make a run through all objects in a RealmList you can use a traditional for loop

```java
for (int i = 0; i < result.size(); i++) {
    User u = result.get(i);
    // ... do something with the object ...
}
```

Or you can take advantage of Iterable

```java
for (User u : result) {
    // ... do something with the object ...
}
```

## Notifications

You can add listener which is executed when a Realm is changed (by another thread or process):

```java
realm.addChangeListener(new RealmChangeListener() {
    @Override
    public void onChange() {
        realm.refresh(); // get all the updates
        // ... do something with the updates (UI, etc.) ...
    }
});
```

You can easily close all listeners:

```java
realm.removeAllChangeListeners();
```

## Linking objects

You can relate objects using links. First a simple data model (a contact can have 0, 1, or more phone numbers):

```java
@RealmClass
public class Phone extends RealmObject {
    private String number;
    // ... setters and getters left out
}

@RealmClass
public class Contact extends RealmObject {
    private String name;
    private RealmList<Phone> phones;
    // ... setters and getters left out
}
```

Adding a contact with two phones:
```java
realm.beginWrite();
Contact contact = new Contact();
contact.name = "John Doe";

Phone phone1 = new Phone();
phone1.number = "555-1234-567";
contact.phones.add(phone1);

Phone phone2 = new Phone();
phone2.number = "555-765-4321";
contact.phones.add(phone2);

realm.add(contact);
realm.commit();
```


## TODO

* Query with link models
* Migration


----

# Classes and methods

In the sections below you find a status of the current implementation, and a comparison with the Objective C interface. **This is not a specification of the API.**


## Realm

* constructor (to open realm files)
* setDefaultDurability
* add (an object)
* beginWrite
* commit
* remove (an object; using an index)
* addChangeListener
* removeChangeListener
* removeAllChangeListeners
* refresh
* ensureRealmAtVersion
* setVersion
* getVersion

### Missing (compared to Cocoa)

* addObjectFromArray (suggested rename: add)
* deleteObjects (suggested rename: remove)
* autorefresh (property)
* read-only (property)


## RealmObject

* realmGetRow
* realmSetRow
* getClass
* class

### Missing (compared to Cocoa)

* allObjects (currently: Realm.allObjects; suggested rename: all)
* allObjectsInRealm (suggested rename: all)
* createInDefaultRealmWithObject (suggested rename: create)
* createInRealm:withObject (suggested rename: create)
* defaultPropertyValues
* ignoredProperties
* objectsInRealm:where (suggested rename: where)
* objectsWhere (suggested rename: where)
* JSONString

## RealmList

* size
* getClass
* first
* last
* get
* clear
* remove

### Missing

* where
* JSONString
* addObject (suggested rename: add)
* addObjectFromArray (suggested rename: add)
* arraySortForProperty:ascending (suggested rename: sort)
* averageOfProperty (suggested rename: average)
* indexOfObject
* indexOfObjectWhere
* insertObject:atIndex (suggested rename: insert)
* maxOfProperty (suggested functionality: return object; suggested rename: max)
* minOfProperty (suggested functionality: return object; suggested rename: min)
* removeLastObject
* replaceObjectAtIndex:withObject (suggested rename: replace)
* sumOfProperty (suggested rename: sum)

----

# Discussion

Should the query example:

RealmList<User> result = realm.where(User.class).greaterThan("age", 10).equalTo("name", "John").findAll();

not read:

RealmList<User> result = User.where.....



