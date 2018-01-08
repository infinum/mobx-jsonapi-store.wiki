Based on the official v1.0 [specification](http://jsonapi.org/format/), all the features should be implemented. If something is missing or not behaving correctly, feel free to [open an issue](https://github.com/infinum/mobx-jsonapi-store/issues/new).

# Limitations

## v4 limitations

* `attributes` and `relationships` shouldn't use same properties
* Possible collisions if `attributes` or `relationships` contain properties already used for internal [Record](Record) needs

## v3 limitations

Version 3 has the same limitations as version 4 and some additional:

The following limitations are addressed in the [v4](Migrating-from-v3-to-v4):
* `attributes` shouldn't contain a `type` or `id` if they're different from the record type or id
* If a local record is referenced in another record, then persisted on the server (id changed), the reference will be lost

# [Content Negotiation](http://jsonapi.org/format/#content-negotiation)

## [Client Responsibilities](http://jsonapi.org/format/#content-negotiation-clients)
* The lib is already setting the required headers, but you can also [extend/override them if needed](config#defaultheaders)

## [Server Responsibilities](http://jsonapi.org/format/#content-negotiation-servers)
* If the server returns any HTTP status 400 or greater (including 406 and 415 mentioned in the spec), the request promise will reject with a [`Response`](Response) object that has its `error` property set (message & HTTP status)

# [Document Structure](http://jsonapi.org/format/#document-structure)

## [Top Level](http://jsonapi.org/format/#document-top-level)
* The lib supports `data`, `errors`, `meta`, `links`, `included`, and `jsonapi` properties:
  * `data`, `error` and `jsonapi` are exsposed in the [`Response`](Response) object
  * `included` is consumed by the [`sync`](Store#sync) method
  * `meta` and `links` values are available on the [Record](Record) with [`getMeta`](Record#getmeta), [`getLinks`](Record#getlinks), [`fetchLink`](Record#fetchlink), [`getRelationshipLinks`](Record#getrelationshiplinks), [`fetchRelationshipLink`](Record#fetchrelationshiplink) and a computed meta property for relationships (`record[relationshipName + 'Meta']`

## [Resource Objects](http://jsonapi.org/format/#document-resource-objects)
* The lib expects `id` and `type` properties, and they're available on the [`Record`](Record) instance
* If the resource has `attributes`, they will be available as regular properties on the [`Record`](Record) instance
* If the resource has `relationships`
  * `links` will be available using the [`getRelationshipLinks`](Record#getrelationshiplinks) method on the record
    * Use [`fetchRelationshipLink`](Record#fetchrelationshiplink) to fetch the link
  * `data` will be used to build the references between models
    * If the store already contains the referenced model or `includes` contains the model it will be available right away on the record: `record[relName]`. Also, the id is available on `record[relName + 'Id']`
    * If the model is "unknown", the id will be available on `record[relName + 'Id']`
  * `meta` is available on `record[relName + 'Meta']`
* If the resource has `links` or `meta`, they will be available with the [`getLinks`](Record#getlinks) and [`getMeta`](Record#getmeta) methods on the record
  * Use [`fetchLink`](Record#fetchlink) to fetch the link

## [Resource Identifier Objects](http://jsonapi.org/format/#document-resource-identifier-objects)
* The lib expects `id` and `type`
* `meta` is available on `record[relName + 'Meta']`

## [Compound Objects](http://jsonapi.org/format/#document-compound-documents)
* The lib supports `included` property
* The lib will add `included` resources as references to the `data` resources
* The `included` resources are treated as regular records, just like the `data` resources, with same features and limitations

## [Meta Information](http://jsonapi.org/format/#document-meta)
* The `meta` property will be available directly on the [`Response`](Response) object

## [Links](http://jsonapi.org/format/#document-links)
* The `links` property is supported, and exposes all links directly on the [`Response`](Response) object
* They are also available in raw form as a `links` property on the [`Response`](Response) object
* `response[linkName]` is a Promise that will resolve to a [`Response`](Response) with either the `data` or `error` property set
  * The link is lazily evaluated, so the request won't be made until you access the property
  * The link can be a string with an URL

## [JSON API Object](http://jsonapi.org/format/#document-jsonapi-object)
* The `jsonapi` property is available on the [`Response`](Response) object instance

## [Member Names](http://jsonapi.org/format/#document-member-names)
* All member names are treated as strings, therefore adhere to the specification
* If a name is not a valid variable name, e.g. `"first-name"`, you can access it as `record['first-name']`

# [Fetching Data](http://jsonapi.org/format/#fetching)

## [Fetching Resources](http://jsonapi.org/format/#fetching-resources)
* Fetch top-level `links`
* Fetch resource-level `links` with [`fetchLink`](Record#fetchlink)
* Fetch `related` link from relationship-level `links` with [`fetchRelationshipLink`](Record#fetchrelationshiplink)

## [Fetching Relationships](http://jsonapi.org/format/#fetching-relationships)
* Fetch relationship-level `links` with [`fetchRelationshipLink`](Record#fetchrelationshiplink)

## [Inclusion of Related Resources](http://jsonapi.org/format/#fetching-includes)
* Supported by providing a `include` property in the request options ([`IRequestOptions`](Interfaces#irequestoptions))

## [Sparse Fieldsets](http://jsonapi.org/format/#fetching-sparse-fieldsets)
* Supported by providing a `fields` property in the request options ([`IRequestOptions`](Interfaces#irequestoptions))

## [Sorting](http://jsonapi.org/format/#fetching-sorting)
* Supported by providing a `sort` property in the request options ([`IRequestOptions`](Interfaces#irequestoptions))

## [Pagination](http://jsonapi.org/format/#fetching-pagination)
* The lib supports top-level links
* The lib allows access to raw links in the `links` property of the [`Response`](Response) object instance
* The lib allows pagination with links, e.g. `response.next` will return a Promise that will resolve to a [`Response`](Response) object with either the `data` or `error` property set
  * The link is lazily evaluated, so the request won't be made until you access the property

## [Filtering](http://jsonapi.org/format/#fetching-filtering)
* Supported by providing a `filter` property in the request options ([`IRequestOptions`](Interfaces#irequestoptions))

# [Creating, Updating and Deleting Resources](http://jsonapi.org/format/#crud)

## [Creating Resources](http://jsonapi.org/format/#crud-creating)
* Creating resources is supported using the [`save`](Record#save) method if the record was created on the client
* Client-Generated IDs are supported
  * set [`useAutogeneratedIds`](Record#static-useautogeneratedids) to `true`
  * override [`autoIdFunction`](Record#static-autoidfunction) so it returns a valid UUID

## [Updating Resources](http://jsonapi.org/format/#crud-updating)
* Updating resources is supported using the [`save`](Record#save) method if the record was not created on the client

## [Updating Relationships](http://jsonapi.org/format/#crud-updating-relationships)
* Direct update of relationships is supported with the [`saveRelationship`](Record#saverelationship) method
* **Tip:** If you want to add a new relationship, use [`assignRef`](Record#assignref)

## [Deleting Resources](http://jsonapi.org/format/#crud-deleting)
* The resource can be deleted with the [`remove`](Record#remove) method on the record

# [Query Parameters](http://jsonapi.org/format/#query-parameters)
* All current communication with the server is using the required naming method

# [Errors](http://jsonapi.org/format/#errors)

## [Processing Errors](http://jsonapi.org/format/#errors-processing)
* The lib will process all HTTP status 400+ as errors

## [Error Objects](http://jsonapi.org/format/#error-objects)
* The error objects will be available in the [`Response`](Response) object under the `error` property (without any modification)