# Pagination example

```typescript
import {config, Store, Record} from 'mobx-jsonapi-store';

config.baseUrl = 'https://example.com/';
const store = new Store();

// Get a list of all users if the API requires pagination
// Note: In normal usage, you should also have some error handling
async function getAllUsers() {
  const users = [];
  let response = await store.fetchAll('user'); // GET https://example.com/user
  users.push(...response.data);
  while (response.next) {
    response = await response.next;
    users.push(...response.data);
  }
  return users;
}
```