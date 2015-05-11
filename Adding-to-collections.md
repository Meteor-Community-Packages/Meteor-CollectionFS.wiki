# On Client
When you need to add files client-side, always call 
`myFSCollection.insert` as the chunked upload will be [handled automatically](https://github.com/CollectionFS/Meteor-CollectionFS/blob/master/packages/collection/api.common.js#L25).  Inserting the FS.File server side via a Meteor.method call will not work since only the file info and not the actual data has been transferred.

# On Server
Calling insert on the server should be done only when you have the file
somewhere on the server filesystem already or you're generating the data
on the server.

## Path

## Remote URL

## Stream

## Buffer

