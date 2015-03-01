### Insert from a Buffer on the Server

In certain circumstances, it might be necessary to perform inserts on the server using data from a `Buffer` object. Here's an example:

```javascript
var request = Meteor.require('request');

request.get({url: url, encoding: null}, Meteor.bindEnvironment(function(e, r, buffer){
  var newFile = new FS.File();
  newFile.attachData(buffer, {type: 'image/png'}, function(error){
    if(error) throw error;
    newFile.name('myGraphic.png');
    
    Images.insert(newFile);
  });
})).auth(null, null, true, accessToken);
```
