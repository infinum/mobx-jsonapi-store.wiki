**This page is still work in progress. For now, it only contains references for the features exposed by the mobx-collection-store.**

# constructor
```typescript
constructor(data?: Array<object>);
```
The collection constructor can receive an previously serialised collection store

# length
The `length` property contains a total number of models in the collection instance.

# static types
The static `types` property should be an array of all custom model classes. More info in the "[Configuring the collection](Configuring-the-collection)" guide.

# add
```typescript
add<T>(model: Array<IModel>): Array<T>
add<T>(model: IModel): T
add<T>(model: Array<any>, type?: IType): Array<T>
add<T>(model: object, type?: IType): T
```

The `add` method can receive an model instance (or an array of instances) or a plain JS object (or an array of them) and the model type. More details in the "[Using the collection](Using-the-collection#adding-models)" guide.

# find
```typescript
find<T>(type: IType, id?: string | number): T
```

The `find` method will return the exact model (if the `id` parameter is provided), or the first model that was found (if the `id` parameter is not provided). If no models match, the value `null` will be returned.

# findAll
```typescript
findAll<T>(type: IType): Array<T>
```

The `findAll` method will return all models of the given type.

# remove
```typescript
remove<T>(type: IType, id?: string | number): T
```

The `remove` method will remove the exact model (if the `id` parameter is provided), or the first model that was found (if the `id` parameter is not provided) from the store. The removed model instance will be returned by the function

# removeAll
```typescript
removeAll<T>(type: IType): Array<T>
```

The `removeAll` method will remode all models of the given type from the collection, and it will return the list of removed model instances.

# reset
```typescript
reset(): void
```

The `reset` method will remove all models from the collection.

# toJS
```typescript
toJS(): Array<IDictionary>
```

The `toJS` method will return the serialised version of the collection. Since this is a plain JS object (actually, an array of objects), it can be transformed to a string and sent trough network or saved to localStorage and be reinitialised later.