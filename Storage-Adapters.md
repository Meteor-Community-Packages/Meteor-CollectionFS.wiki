There are currently three available storage adapters, which are in separate
packages. Refer to the package documentation for usage instructions.

* [cfs:gridfs](https://github.com/CollectionFS/Meteor-cfs-gridfs): Allows you to save data to mongodb GridFS.
* [cfs:filesystem](https://github.com/CollectionFS/Meteor-cfs-filesystem): Allows you to save to the server filesystem.
* [cfs:s3](https://github.com/CollectionFS/Meteor-cfs-s3): Allows you to save to an Amazon S3 bucket.

Storage adapters also handle retrieving the file data and removing the file data
when you delete the file.