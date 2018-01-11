# Setting up basic options

To use the network layer, you should check/update the following options:

* Store [`baseUrl`](config#baseurl) - The base path to the API. Default is `"/"`, but could be something like `"https://example.com/api/"`
* Record [`endpoint`](Record#static-endpoint) - Path to the model type on the API. If not defined, it will use the model type. This can be used if the url needs to be prefixed (e.g. model scoping) or e.g. if the url is in plural, but the model type is in singular
* [`fetchReference`](config#fetchreference) - Set to `window.fetch` by default, but can be set to some other `fetch` implementation, e.g. `isomorphic-fetch`
* [`defaultHeaders`](config#defaultheaders) - Headers that will be sent with every request. By default, it is setting the `content-type` header [according to the JSON API specification](JSON-API-Spec#client-responsibilities)

***

If you want to use some other method of communication with the server (e.g. jQuery, superagent or axios), you can override the [`baseFetch`](config#basefetch) method.

If you need to set some custom headers which depend on the data in the store, you can override the [`storeFetch`](config#storefetch) method.

***

For a detailed specification of the available options, check out the [config options](config).