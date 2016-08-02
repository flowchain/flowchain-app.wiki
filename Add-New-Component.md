How to add a new component to flowchain.

1. Publish your component to npm

2. Open ```lib/main.js``` file.

3. Require your component.

```
var components =[
  ...
  require('io.flowchain.console')
];
```