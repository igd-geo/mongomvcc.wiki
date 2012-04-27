# Roadmap/Ideas for Contributing

MongoMVCC already works quite well, but there's still a lot of room for improvement. Here are some things we might implement in the future. Please consider these points also as ideas for contributing to the project. If you would like to implement one or more features yourself, don't hesitate and fork our project. *Any help is welcome!*

## Features

* Add methods to find dangling objects
  * <del>Documents not referenced in any commit (left-overs from aborted transactions)</del> *(done)*
  * <del>Commits that do not belong to a named branch</del> *(done)*
* Add possibility to squash several commits into one
* (Probably: merging two or more branches into one)
* (Probably: rebasing branches)

## Optimization

* Currently, if an object is retrieved from the database, the library first checks if it actually is in the branch/version currently checked out. Therefore it compares the object's OID with the ones in the index. In order to do that, the whole object is loaded from the database--even if it is not needed afterwards. This somewhat optimistic strategy leads to a performance hit, especially when there are a lot of objects which are not in the current branch/version. There are some optimization strategies which avoid loading too many documents. For example, each document contains redundant information about its lifetime. This enables the library to filter out non-relevant documents on the database level already. More optimization strategies should be implemented in the future.
* Commits currently just save information about what has been changed since the last commit. If there are a lot of commits, checking out a branch/version may take some time. In the future one could differentiate between A and B commits. A commits would contain the whole index (without deleted objects) and B commits would only contain changes.
* Currently, each thread owns a separate index. In the future a pool of index objects could be created, so several threads could share the same index (for example if they only do read operations). If one thread performs a write operation, the index instance should be cloned before. The index instances in the pool could also be kept in memory, even if there is no thread accessing the database anymore. This would allow other threads in the future to quickly checkout branches/versions, if they have already been indexed.
* Keeping all index instances in memory may eventually lead to `OutOfMemoryError`s. Alternatively, indexes could be swapped out or the index could be kept completely within the database (if that's possible).
* There is a maximum BSON document size which directly affects the maximum size of commits in the database (and therefore the maximum number of dirty objects in the index). We may have to introduce chunked commits where each chunk adheres the maximum BSON document size.

## API

* MongoMVCC introduces its own API, so using existing tools such as object mappers is not possible. It would really be cool, if MongoMVCC could implement interfaces from the MongoDB Java driver. Unfortunately, the Java driver makes heavy use of abstract classes instead of interfaces. Moreover the Java driver's API contains too many methods we'd rather like to hide, because they break the MVCC pattern.
* Currently, we have to differentiate between `VCollection`s and `VLargeCollection`s which are able to handle large binary data. In the future these two classes should be merged and better heuristics should be implemented.

## Documentation

* There can't be enough documentation for a software library, especially when it's OpenSource. If you have any ideas for the *JavaDoc* or the *Wiki* don't hesitate to contribute them. The Wiki is publicly editable.