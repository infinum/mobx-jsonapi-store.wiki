The default store should be extended in case we want to use [custom models](Defining-models). In this case, we need to define a [`types`](Store#static-types) property on the extended class that contains a list of all defined models:

```javascript
class MyStore extends Store {}
MyStore.types = [Person, Pet];

const store = new MyStore();
```