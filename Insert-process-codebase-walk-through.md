The following list represents just the key phases in a successful insert process since the comprehensive flow can be reviewed in the [source](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L25)

There are three primary phases in the insert, with the process differing slightly on the first two if the file is sourced from the client.

1. Inserting into the underlying collection
2. Transferring data into the TempStore
3. Making copies into the supplied stores

## Insert on client
* File is [validated](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L41) based on defined filters.
* [1] Document [inserted](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L52) into underlying Minimongo collection (suffixed with .files)
* [2] [Upload of the file data begins](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L25) (implementing [this method](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/upload-http/upload-http-client.js#L120)) where it is chunked and queued using a queue from the [http-upload](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/upload-http/upload-http-client.js#L60) package. Each task in the [client's queue](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/upload-http/upload-http-client.js#L243) is a [sub-queue](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/upload-http/upload-http-client.js#L159) containing the chunks for each file.
* Each chunk received via the [HTTP PUT request](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/upload-http/upload-http-client.js#L24) is [piped to the registered TempStore](https://github.com/CollectionFS/Meteor-CollectionFS/blob/899cdd617347c06fdf427cd03eee57d71f5e137f/packages/access-point/access-point-handlers.js#L276)

_Remaining steps are common_

## Insert on server
* File is validated based on defined filters.
* [1] Document inserted into underlying Mongo collection (suffixed with .files)
* [2] The [read stream for the file](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/file/fsFile-server.js#L62) is [piped to the registered TempStore](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L32)

_Remaining steps are common_

* [3] FileWorker [observes the collection](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/worker/fileWorker.js#L26) for files that have been uploaded but not yet stored to trigger [saveCopy](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/worker/fileWorker.js#L162).
* A TempStore [readStream](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/tempstore/tempStore.js#L348), with [optional write and read](https://github.com/CollectionFS/Meteor-CollectionFS/blob/ead7f7888c40bae0f6696d44c524300aca64c203/packages/storage-adapter/storageAdapter.server.js#L260) [transformations](https://github.com/CollectionFS/Meteor-CollectionFS/blob/ead7f7888c40bae0f6696d44c524300aca64c203/packages/storage-adapter/storageAdapter.server.js#L85), is [piped](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/worker/fileWorker.js#L176) to each [defined store](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/common.js#L21).
* FileWorker also [observes the collection](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/worker/fileWorker.js#L46) for files where each store is complete, triggering the [removal of the TempStore file](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/tempstore/tempStore.js#L172) into each defined store. 

## Proposed changes to this page from the work in [PR 667](https://github.com/CollectionFS/Meteor-CollectionFS/pull/667)
* In memory queue to govern the server side TempStore transfer.
* [3] When the TempStore writeStream ends, the TempStore already [emits a `stored` event](https://github.com/CollectionFS/Meteor-CollectionFS/blob/899cdd617347c06fdf427cd03eee57d71f5e137f/packages/tempstore/tempStore.js#L322), which the collection [hears](https://github.com/CollectionFS/Meteor-CollectionFS/blob/899cdd617347c06fdf427cd03eee57d71f5e137f/packages/collection/common.js#L140) and then [emits an `uploaded` event](https://github.com/CollectionFS/Meteor-CollectionFS/blob/899cdd617347c06fdf427cd03eee57d71f5e137f/packages/collection/common.js#L143). This event is heard within the same process, and creates a `saveCopy` job per store in a persistent queue. If using GridFS or S3 for the Stores (TempStore included), any Worker in a separate process can complete the job by observing the queue.
* A separate collection-observer package observes and triggers the creation of a `removeTempFile` job when all stores are complete. This needs to be isolated to a single instance in the system to avoid duplicates.