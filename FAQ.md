# Frequently Asked Questions

## Why MongoMVCC instead of XYZ?

If you ask yourself if MongoMVCC is the right tool for you, then please have a look at our [[Why should I use MongoMVCC?|Why should I use MongoMVCC]] page which also includes a comparison to other solutions.

## How fast is it?

MongoMVCC is almost as fast as plain old MongoDB. Of course, the MVCC implementation adds a slight overhead, especially when querying documents. We added several optimization techniques to make sure this overhead is as small as possible (more optimizations will follow in the future) and so we think it is completely neglectable for most applications.

## Is it stable?

We are using MongoMVCC at [Fraunhofer IGD](http://www.igd.fraunhofer.de) for our 3D geospatial data management solution [CityServer3D](http://www.cityserver3d.de). This product has been used in production for several years. However, MongoMVCC is quite new and do not have a lot of practical experience with this certain component yet. Nonetheless, we're continuously developing the CityServer3D and every improvement to MongoMVCC will also be made public on GitHub.