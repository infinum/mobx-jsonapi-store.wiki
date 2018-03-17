# Initialisation

The store can be initialised without any parameters, or it can receive a previously serialised store. To serialise a store, the [`toJS`](Store#toJS) method should be used:

```javascript
const storeA = new Store();
storeA.add({firstName: 'John', 'person');
const data = storeA.toJS();

const storeA = new Store(data);
console.log(storeA.length); // 1
```

# Adding models
Models can be added to a store in five ways:
1. Using the [`sync`](Store#sync) method and passing the raw JSON API response
2. As an existing model instance: `store.add(modelInstance);`
3. As an array of existing model instances: `store.add([modelInstanceA, modelInstanceB]);`
4. As an plain object and a model type: `store.add(plainObject, modelType);`
5. As an array of plain objects and a model type: `store.add([plainObjectA, plainObjectB], modelType);`

The returned value will be a model instance or an array of model instances.

**Note:** When adding an array of plain JS objects, all of them need to be of the same type.

# Finding models
## Find all models of a certain type
This can be done in two ways:

```javascript
// The collection will expose properties that have same names as the registered model types.
console.log(collection.person); // An array of models

console.log(collection.findAll('person')); // An array of models
```

## Finding an exact model

```javascript
console.log(collection.find('person', 1));
```

## Finding a first model of a certain type

```javascript
console.log(collection.find('person'));
```

**Note:** If there are multiple models, it will most likely return the one that was added first, but the order is not guaranteed.

# Removing models

```javascript
// Removing an exact model
collection.remove('person', 1);

// Remove all models of a certain type
collection.removeAll('person');

// Empty the collection
collection.reset();
```

# Destroying a model

A model can be removed from the local store and from the API using the [`destroy`](Store#destroy) method

# Updating models

Existing properties on models can be updated with normal property assignments. There are also three methods that can be used: [`assign`](Model#assign), [`assignRef`](Model#assignref) and [`update`](Model#update):

```javascript
const john = collection.add({firstName: 'John', lastName: 'Doe'}, 'person');
const jane = collection.add({firstName: 'Jane', lastName: 'Doe'}, 'person');

// Should be used only for existing properties
john.lastName = 'Smith';

// Can be used for existing and new properties
john.assign('age', 42);

// Assign a dynamic reference to a model
john.assignRef('spouse', jane);

// Update multiple values
john.update({lastName: 'Williams', age: 25, spouse: null, city: 'San Francisco'});
```

To save the changes to the API, you can use the record [`save`](Record#save) method.

**Note:** Direct assignment should not be used for new properties because the added property won't be observable (this is a MobX limitation).

***

For specifics about the exact parameters that can be used with the mentioned methods, check out the [Store API reference](Store).