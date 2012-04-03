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

## Why not plain old MongoDB?


