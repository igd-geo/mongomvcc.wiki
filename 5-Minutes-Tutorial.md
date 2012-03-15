Using MongoMVCC is quite easy. If you're already familiar with [MongoDB](http://www.mongodb.org) and [Git](http://git-scm.com) learning MongoMVCC should be piece of cake. First of all, you have to [[install MongoMVCC|Installing-MongoMVCC]] and include it in your classpath. After that, please follow the steps given below.

The project repository also contains the [complete source code](https://github.com/igd-geo/mongomvcc/blob/master/examples/five-minutes-tutorial/src/main/java/de/fhg/igd/mongomvcc/fiveminutes/FiveMinutes.java) of this tutorial.

## 1. Connect to a database

Let's start with creating a new database. The following example uses `MongoDBVFactory` to do that:

```java
VFactory factory = new MongoDBVFactory();
VDatabase db = factory.createDatabase();
db.connect("mongomvcc-five-minutes-tutorial");
```

The `connect()` method automatically creates the database if it does not exist yet.

Now we have to checkout a branch to work with. The main branch which exists in all databases managed by MongoMVCC is called `master`:

```java
VBranch master = db.checkout(VConstants.MASTER);
```

An application can of course checkout different branches at the same time. This is how MongoMVCC implements concurrent access. Each branch can be seen as a snapshot of the database at the time it has been checked out.

## 2. Put something into the index

MongoMVCC stores database documents in collections, just like MongoDB does. We can access collections through the branch we just checked out:

```java
VCollection persons = master.getCollection("persons");
```

The `getCollection()` method automatically creates the collection if it does not exist yet. We can now create a document and insert it into the collection:

```java
Map<String, Object> elvis = factory.createDocument();
elvis.put("name", "Elvis");
elvis.put("age", 3);
persons.insert(elvis);
```

Each database document implements the `Map<String, Object>` interface. The `createDocument()` method is a shortcut for creating such objects in an optimized way. Although MongoMVCC can handle any implementation of `Map<String, Object>` you should try to use the factory whenever possible. Internally `MongoDBVFactory` creates `DBObject` instances which also implement this interface but can be passed directly to the MongoDB Java driver.

Let's just add another document:

```java
persons.insert(factory.createDocument("name", "Peter"));
```

Compared to the first document, this one lacks the attribute `age`. MongoMVCC does not enforce a special schema. You can put literally any document you like into the collection.

## 3. Commit index to the database

Up to now, we worked completely isolated. No other thread/process was able to see the documents we inserted--even if it checked out the same branch as we did. MongoMVCC already inserted the documents into the database but still hides them from other threads/processes. In order to make them visible, we will have to create a commit:

```java
long firstCid = master.commit();
```

If another thread or process now connects to the database and checks out the `master` branch it will be able to see the documents we inserted.

_Tip_: You can use the index to simulate transactions like they are known from relational databases. Committing the index to the database is just like committing a transaction. If you would like to do a rollback, just don't commit the index.

## 4. Read documents from the database

Let's now check if all objects really have been added to the collection:

```java
VCursor c = persons.find();
for (Map<String, Object> person : c) {
  System.out.print("Person { name: " + person.get("name"));
  if (person.containsKey("age")) {
    System.out.print(", age: " + person.get("age"));
  }
  System.out.println(" }");
}
```

This snippet will print out the following:

```txt
Person { name: Elvis, age: 3 }
Person { name: Peter }
```

It seems that everything works as expected. We can also use the `findOne()` method to retrieve a single document:

```java
Map<String, Object> elvis2 = persons.findOne(factory.createDocument("name", "Elvis"));
if (elvis2 != null) {
  System.out.println("Elvis lives!");
}
```

This code will indeed print out: `Elvis lives!`

## 5. Make another commit

Let's now create another commit. Imagine some time passed by and Elvis has become one year older. Apart from that, another guy called Max was born. For Max we will create a new document. For Elvis, we will reuse the document we inserted into the collection before:

```java
persons.insert(factory.createDocument("name", "Max"));
elvis.put("age", 4);
persons.insert(elvis);
master.commit();
```

When a document is inserted into the database via MongoMVCC it will automatically be assigned a unique ID if it doesn't have one yet. The so-called UID is stored in the document's `uid` attribute. We can update Elvis' age in the database by inserting a document with the same UID.

## 6. Checkout a previous version

In fact, documents cannot be changed in the database. MongoMVCC simply hides the old version if you insert a newer one. This makes it possible to return to the old version at any time. First, let's check the current database contents:

```java
System.out.println("There are " + persons.find().size() + " persons");
Map<String, Object> elvis3 = persons.findOne(factory.createDocument("name", "Elvis"));
System.out.println("Elvis is now " + elvis3.get("age") + " years old");
```

This snippet will print out the following:

```txt
There are 3 persons
Elvis is now 4 years old
```

In step 3 we saved the first commit's ID (CID) in the variable `firstCid`. We can now use that ID you check out a previous version of the database:

```java
VBranch oldMaster = db.checkout(String.valueOf(firstCid));
VCollection oldPersons = oldMaster.getCollection("persons");
System.out.println("Previously, there were only " + oldPersons.find().size() + " persons");
Map<String, Object> oldElvis = oldPersons.findOne(factory.createDocument("name", "Elvis"));
System.out.println("Last year, Elvis was " + oldElvis.get("age") + " years old");
```

The old version of the database did not contain `Max` and `Elvis` was still 3 years old. So, this code will print out the following:

```txt
Previously, there were 2 persons
Last year, Elvis was 3 years old
```

## 7. Drop the database

At the end we should do some clean up:

```java
db.drop();
```

This will delete the database irreversibly.

_Congratulations, you're now ready to use MongoMVCC. Have fun!_