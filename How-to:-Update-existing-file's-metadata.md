Knowing the file's `_id`, you can call `update` on the `FS.Collection` instance:

```js
myFSCollection.update({_id: fileId}, {$set: {'metadata.foo': 'bar'}});
```

If you have the `FS.File` instance, you can call `update` on it:

```js
myFsFile.update({$set: {'metadata.foo': 'bar'}});
```
