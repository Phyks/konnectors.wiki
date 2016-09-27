Here is a template for a typical new empty connector:

```javascript
var baseKonnector = require('../lib/base_konnector');

var Bill = require('../models/bill');


var connector = module.exports = baseKonnector.createNew({
  name: "Do",
  fields: {
    login: "text",
    password: "password",
    folderPath: "folder"
  },
  models: [Bill],
  fetchOperations: [
  ]
});
```