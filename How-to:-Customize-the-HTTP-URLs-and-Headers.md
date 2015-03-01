CollectionFS automatically mounts an HTTP access point that supports secure
GET, PUT, HEAD, and DELETE requests for all FS.Collection instances.

To change the base URL for the endpoints:

*common.js*

```js
FS.HTTP.setBaseUrl('/files');
```

It's important to call this both on the server and on the client. Also be sure
that the resulting URL will not conflict with other resources.

To add custom headers for files returned by the GET endpoint:

*server.js or common.js*

```js
FS.HTTP.setHeadersForGet([
  ['Cache-Control', 'public, max-age=31536000']
]);
```
