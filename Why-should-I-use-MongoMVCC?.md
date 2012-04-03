Here are the five top reasons why you should use MongoMVCC:

1. *Because it's fast.*  
   MongoMVCC is is based on [MongoDB](http://www.mongodb.org/) which is one of the most scalable and high-performance NoSQL databases on the market.
2. *Because it never forgets.*  
   MongoMVCC keeps a complete history of all your data. It enables you to access old versions of your documents at any time.
3. *Because it's rock solid.*  
   MongoMVCC uses the principles known from distributed version control systems such as [Git](http://git-scm.com/). Documents added to the database will not be visible until you make a *commit*. This guarantees consistency and full isolation.
4. *Because it's lock-free.*  
   Even though MongoMVCC provides consistency and isolation it completely works without locks. This assures high performance on multi-core systems.
5. *Because it's cool.*  
   MongoDB is cool (I'm sure you agree with that), MVCC is cool, ergo MongoMVCC is cool! :-)

*Disclaimer: There's nothing such as a one-fits-it-all DBMS. One of the nicest things about NoSQL databases is that you have a very large number to choose from and there is almost always one solution that meets your requirements. So, please first think about your requirements and then check if MongoMVCC is the right tool for you. Please also make sure you read the* Reasons for not using MongoMVCC *section below.*

## Why not plain old MongoDB?

MongoDB is by no doubt one of the most elaborate NoSQL databases. Nonetheless, it is also very simple. There's nothing such as versioning nor does it implement the ACID paradigm. Of course this is also one of the reasons why MongoDB is so fast. Usually, you can only implement these features with locks which would make the DBMS a lot slower.

However, MongoMVCC works completely without locks. It is almost as fast as plain old MongoDB, but also offers features such as consistency and full isolation (known from ACID). Moreover it allows accessing the full history of your data. It does this by mimicking a distributed version control system. Documents added to the database will only be visible after you made a commit. Committing to the database is of course an atomic operation--i.e. only one more document will be added.

## Why not CouchDB?

## Reasons for not using MongoMVCC
