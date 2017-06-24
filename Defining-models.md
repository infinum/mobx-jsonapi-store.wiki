**Note:** If you're defining your own models, you also need to update the [store configuration](Configuring-the-store).

***

The models can be defined by extending the [`Record`](Record) class. When extending the [`Record`](Record) class, the minimal thing you should do is to define a unique [`type`](Record#static-type) - this should be the type defined in the JSON API model:

```javascript
import {Record} from 'mobx-jsonapi-store';

class Person extends Record {}
Person.type = 'person';
```

Other things that can be defined that are specific to the library are [References](References) with the [`refs`](Record#static-refs) property, and default values with the [`defaults`](Record#static-defaults) property:

```javascript
class Pet extends Record {}
Pet.type = 'pet';
Pet.refs = {owner: 'person'};
Pet.defaults = {
  age: 0,
};
```

In order to ensure some properties are always observables, no matter what is given in the constructor, you should define those properties in [`defaults`](Record#static-defaults). It is enough to set them to `null`.

If you're using TypeScript, you can define the model in the following way:

```typescript
class Pet extends Record {
  static type = 'pet';
  static refs = {owner: 'person'};
  static defaults = {age: 0};
}
```