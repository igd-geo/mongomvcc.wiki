# MongoMVCC documentation

MongoMVCC implements the Multiversion Concurrency Control paradigm (MVCC) on top of [MongoDB](http://www.mongodb.org). MVCC allows lock-free concurrent database access. Since every connection gets its own database snapshot (also known as _version_ or _commit_) database reads and writes can be performed concurrently without compromising the data's consistency.

The MVCC implementation in MongoMVCC has mostly been inspired by [Git](http://git-scm.com) and so it uses almost the same terms and techniques. With MongoMVCC you can _checkout_ multiple _branches_ of your database, create consistent _commits_ and review the _history_ of your data. Advanced features like _merging_ or _rebasing_ will follow in the future.

_We're currently transferring the MongoMVCC library to GitHub. More information will follow in the next few days._

## About

1. [[Why should I use MongoMVCC?|Why should I use MongoMVCC]]
2. [[FAQ]]

## Getting started

1. [[Installing MongoMVCC]]
1. [[5 Minutes Tutorial]]
1. [[Terms and Techniques]]

## Contributing

1. [[Building MongoMVCC from source]]
2. [[Roadmap/ideas for contributing]]