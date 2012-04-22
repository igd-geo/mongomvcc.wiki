# MongoMVCC documentation

MongoMVCC implements the Multiversion Concurrency Control paradigm (MVCC) on top of [MongoDB](http://www.mongodb.org). MVCC allows lock-free concurrent database access. Since every connection gets its own database snapshot (also known as _version_ or _commit_) database reads and writes can be performed concurrently without compromising the data's consistency.

The MVCC implementation in MongoMVCC has mostly been inspired by [Git](http://git-scm.com) and so it uses almost the same terms and techniques. With MongoMVCC you can _checkout_ multiple _branches_ of your database, create consistent _commits_ and review the _history_ of your data. Advanced features like _merging_ or _rebasing_ will follow in the future.

## About

1. [[Why should I use MongoMVCC?|Why should I use MongoMVCC]]
2. [[Papers and Slides]]
3. [[FAQ]]

## Getting started

1. [[Installing MongoMVCC]]
1. [[5 Minutes Tutorial]]

## Working with MongoMVCC

1. [[Terms and Techniques]]
2. [API documentation (javadoc)](http://igd-geo.github.com/mongomvcc/api/current/)

## Contributing [![Build Status](https://secure.travis-ci.org/igd-geo/mongomvcc.png?branch=master)](http://travis-ci.org/igd-geo/mongomvcc)

1. [[Building MongoMVCC from source]]
2. [[Roadmap/ideas for contributing]]