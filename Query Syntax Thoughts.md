### Fluent vs Expresion based query syntax

Our old interface used a [fluent interface](http://en.wikipedia.org/wiki/Fluent_interface) for the query syntax. It was pretty easy to use and readable, but it had few limitations:

* Dependent on (user facing) generated classes for type safety.
* Dynamic version needing lots of string lookups (and more cumbersome syntax).
* Hard (bordering on impossible) to express advanced concepts like comparing columns, arithmetics, and subqueries.
* Difficult to compose queries.
* Readability really suffers as soon as the queries get moderately complex.

To get around these limitations, the core now supports an expression syntax. This uses the concept of property objects (column objects in core parlance), which you can use as building block for query expressions.

### Expression syntax example

Here is a suggestion on how the equivalent syntax could look in Java:

```java
// Get query accessors for properties
StringProperty name = Person.stringProperty("name");
IntProperty    age  = Person.intProperty("age");
ObjectProperty boss = Person.objectProperty("boss");
ListProperty   employees = Person.listProperty("employees");


// get the first matching object
Person john = Person.find(name.eq("John"));

// get all matcing objects (with multiple conditions)
RealmList<Person> teens = Person.where(age.gt(13).and(age.lt(19)));
RealmList<Person> teens = Person.where(age.between(13, 19))); // shortcut for same

// object equality
RealmList<Person> johns  = Person.where(boss.eq(john));
RealmList<Person> noBoss = Person.where(boss.isNull());

// queries into sub-objects (assumption:  find persons whose bosses all begin with the letter "J")
RealmList<Person> jboss = Person.where(name.from(boss).beginWith("J"));

// comparing properties (find persons same age as their boss)
RealmList<Person> sameAge = Person.where(age.eq(age.from(boss)));

// Arithmetic in query: (age - boss.age) > 10
RealmList<Person> tenOlder = Person.where(age.minus(age.from(boss)).gt(10));

// Sub-queries (find all persons whose male emplyees have an average age less than 30)
RealmList<Person> avgAge = Person.where(age.from(employees.where(sex.eq("male"))).avg().lt(30));


// queries on RealmLists (so you only search for objects that are members of this list)
RealmList<Person> youngEmployees = john.getEmployees().where(age.lt(25));
```

### Aggregates

The same syntax also makes it easy to do type safe aggregates:

```java
// Get query accessors for properties
IntProperty age  = Person.intProperty("age");

int sumAge = age.sum();
int minAge = age.min();
int maxAge = age.max();
double averageAge = age.avg();

// Doing aggregates on specific RealmLists
int avgEmployeeAge = age.from(john.getEmployees()).avg();
```

### Drawbacks

The main drawback of this syntax is that getting the property accessors is an annoying bit of boilerplate code. In dynamic languages we can just add them as class properties so you can get them with the most obvious syntax. So instead of:
```java
IntProperty age = Person.intProperty("age");
```
You can just do:
```python
age = Person.age
```

But that is hard in Java (unless we also generate the user facing classes). It would be really nice if we could find a way to simplify it and make the syntax more lightweight.

### Evaluating syntax from other java databases

**OhmDB:**

In OhmDB, they use a `QueryHelper` method to create an intermediate object that contains all the properties for use as identifiers within the query:

```java
User u = users.queryHelper();

users.where(u.fullName).eq("Bella Santorini").and("age", int.class).gte(20).print();
```

**GreenDAO:**

In GreenDAO everything is based on pre-generated classes (not from annotations, but from an external code generator). So they add a sub object called `Properties` with accessors for individual properties:

```java
List joes = userDao.queryBuilder().where(Properties.FirstName.eq("Joe")).list();
```

----

## Discussion

### Alternative and-syntax

@rrrlasse : What if "and" worked like this: `RealmList<Person> teens = Person.where(and(age.gt(13), age.lt(19)));`

@astigsen : I am not sure it will be a good idea to create a standalone `and()` method. It is such a generic name that you never know if it will conflict with someone else's usage.

### Complexities...
@robert.waldrop

Side Note:  Would ideally like to use the GreenDao generated fields.

Things determined to be necessary:
*  Some kind of RealmQuery/QueryExpression object that builds the query request parameters/language
*  Remove where() from Realm class.
*  The Property classes (e.g. IntProperty) require a Realm instance or a Context.  
This is slightly annoying but not unexpected.  

Thought provoking points:
*  Creating a Property requires a static method
*  Do we use the RealmQuery object or refer to the TableQuery from the Property objects
*  Do we have the [Type]Properties pass around RealmQueries
*  Do we want to have the QueryExpression distill itself for a call or incrementally call the Realm.  For performance, 
ideally would rather minimize queries made.  But in some cases there is a need for a query before the where().
*  There are some static methods required in the RealmObject such as find/where which pose a substantial complexity 
on RealmObjects.  Ideally realm objects would be simple.
*  The from() is unique in that it can be called on a QueryExpression or a List<RealmObject>
*  There are obviously situations where nested complexity can be high and this could pose challenges for testing and performance e.g.  Person.where(name.from(Dog.where(name.from(Person.where(age.gt(age.from(Person.where(name.endsWith("a"))))))));