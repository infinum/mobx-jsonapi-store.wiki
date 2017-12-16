# ICollection
[Collection](Collection) interface

# IModelConstructor
Interface for the [Model](Model) constructor

# IModel
Interface for the [Model](Model) instance

# IReferences
Interface for the [`refs`]([Model#static-refs]) definition.

# IDictionary
Basic key/value interface

# ICache
Cache interface for [`fetch`](Store#fetch) and [`fetchAll`](Store#fetchall) methods

# IFilters
Interface for the filters property in the `IRequestOptions`

# IHeaders
Interface for the request headers object

# IRequestOptions
Interface for the request options object. Can contain, [`headers`](JSON-API-Spec#client-responsibilities), [`sort`](JSON-API-Spec#sorting), [`filter`](JSON-API-Spec#filtering), [`include`](JSON-API-Spec#inclusion-of-related-resources) and [`fields`](JSON-API-Spec#sparse-fieldsets)

# IStoreFetchOpts
Fetch options used by the [storeFetch](config#storefetch) and [transformRequest](config#transformrequest) methods.

```typescript
interface IStoreFetchOpts {
  url: string;
  options?: IRequestOptions;
  data?: object;
  method: string;
  store: Store;
}
```

# IRawResponse
Raw response returned by the [`baseFetch`](config#basefetch) and received by the [`Response`](Response). Includes the JSON API specific [`data`](JSON-API-Spec#top-level), [`error`](JSON-API-Spec#top-level) and [`jsonapi`](JSON-API-Spec#top-level) properties and library specific `headers`, `requestHeaders` and `status` properties.

# IResponseHeaders
Interface for the [Headers](https://developer.mozilla.org/en-US/docs/Web/API/Headers) object

# JsonApi

## IIdentifier
A valid JSON API identifier

## IJsonApiObject
A valid `jsonapi` property interface

## ILink
A valid JSON API link

## IError
A valid JSON API error object

## IRelationship
A valid JSNO API relationship object

## IRecord
A valid JSON API record object

## IResponse
A valid JSON API response

## IRequest
A valid JSON API request body