# Pug.HttpApiClient

A small, decorator-based HTTP API client for .NET.

`Pug.HttpApiClient` sits between raw `HttpClient` and a full-blown generated API client. It gives you a
base-URL-anchored client, a pluggable way to attach cross-cutting concerns (authentication, tracing
headers, tenant identifiers, API keys) to outgoing requests, JSON convenience extensions, and a
mapping from unsuccessful HTTP status codes to typed .NET exceptions.

## What this package provides

| Type | Purpose |
| --- | --- |
| `HttpApiClient` | The client implementation — verb methods, decorator dispatch, URL composition, status-to-exception mapping. |
| `AuthorizationHeaderDecorator` | Sets a fixed `Authorization: <scheme> <value>` header on every request. |
| `BasicAuthenticationMessageDecorator` | HTTP Basic authentication, with the encoding handled for you. |
| `Pug.HttpApiClient.Json.IHttpApiClientJsonExtensions` | Generic JSON send/receive extensions over `IHttpApiClient`. |
| `Helpers.HttpBase64Encode` | Base64 with the correct HTTP header charset, for hand-built credentials. |

The contracts this package is built on — `IHttpApiClient`, `IHttpClientDecorator`,
`IHttpRequestMessageDecorator`, `DecorationContext`, `MessageDecorationContext`, `ApiClient` and the
exception types — live in **`Pug.HttpApiClient.Common`**, which is a dependency and comes in
transitively. `Pug.Core` supplies `AuthorizationException`. You do not need to reference either
explicitly to use this package; reference `Pug.HttpApiClient.Common` directly only from assemblies
that declare API contracts without depending on an implementation.

Target frameworks: `netstandard2.0`, `netcoreapp2.1`, `netcoreapp3.1`, `net5.0`, `net6.0`, `net8.0`,
`net10.0`.

On `netstandard2.0` and `netcoreapp2.1` the JSON extensions use **Newtonsoft.Json**; on every newer
target they use **System.Text.Json**. This is the main behavioural difference between targets — see
[JSON extensions](#json-extensions).

Licensed under AGPL-3.0-or-later.

---

## What `HttpApiClient` is

`HttpApiClient` is an implementation of `IHttpApiClient` that wraps `IHttpClientFactory` and exposes
one method per HTTP verb:

```csharp
Task<HttpResponseMessage> GetAsync   ( string path, MediaTypeWithQualityHeaderValue mediaType, IDictionary<string,string> headers, IDictionary<string,string> queries );
Task<HttpResponseMessage> PostAsync  ( string path, HttpContent content, MediaTypeWithQualityHeaderValue mediaType, IDictionary<string,string> headers = null, IDictionary<string,string> queries = null );
Task<HttpResponseMessage> PutAsync   ( string path, HttpContent content, MediaTypeWithQualityHeaderValue mediaType, IDictionary<string,string> headers, IDictionary<string,string> queries );
Task<HttpResponseMessage> PatchAsync ( string path, HttpContent content, MediaTypeWithQualityHeaderValue mediaType, IDictionary<string,string> headers, IDictionary<string,string> queries );
Task<HttpResponseMessage> DeleteAsync( string path, IDictionary<string,string> headers = null, IDictionary<string,string> queries = null, MediaTypeWithQualityHeaderValue mediaType = null );
```

It adds four things on top of `HttpClient`:

1. **A base URL with a base path.** You construct the client with a full URL such as
   `https://api.example.com/v2`. The client splits it into `BaseAddress`
   (`https://api.example.com`) and `BasePath` (`/v2`); every `path` you pass to a verb method is
   appended to `BasePath`.
2. **Decorators.** Two extension points — one per `HttpClient`, one per `HttpRequestMessage` — let you
   attach headers and query parameters without touching call sites. See
   [Decorators](#decorators-ihttpclientdecorator-vs-ihttprequestmessagedecorator).
3. **Status-to-exception mapping.** Unsuccessful responses are translated into typed exceptions rather
   than being handed back for the caller to inspect. See [Error handling](#error-handling).
4. **JSON extensions.** `Pug.HttpApiClient.Json.IHttpApiClientJsonExtensions` adds generic
   serialize/deserialize overloads over `IHttpApiClient`. See [JSON extensions](#json-extensions).

### Constructing a client

```csharp
public HttpApiClient(
    Uri baseUrl,                                              // or string
    IHttpClientFactory httpClientFactory,
    IEnumerable<IHttpClientDecorator> clientDecorators = null,
    IEnumerable<IHttpRequestMessageDecorator> messageDecorators = null );
```

`baseUrl` and `httpClientFactory` are required; both throw `ArgumentNullException` when null. Either
decorator collection may be null or empty.

```csharp
IHttpClientFactory factory = serviceProvider.GetRequiredService<IHttpClientFactory>();

IHttpApiClient client = new HttpApiClient( "https://api.example.com/v2", factory );

// GET https://api.example.com/v2/widgets/42
HttpResponseMessage response = await client.GetAsync(
        "widgets/42",
        new MediaTypeWithQualityHeaderValue( "application/json" ),
        headers: null,
        queries: null );
```

### URL construction

| Member | Value for `https://api.example.com/v2` |
| --- | --- |
| `BaseUrl` | `https://api.example.com/v2` — the URL you supplied, unchanged |
| `BaseAddress` | `https://api.example.com` — scheme, host and port only |
| `BasePath` | `/v2` — the path, with any trailing `/` trimmed |

The request URI is `BaseAddress` + `BasePath` + `/` + `path`. Leading slashes on `path` are trimmed, so
`"widgets"` and `"/widgets"` produce the same URL. Passing a null or whitespace `path` targets
`BasePath` itself.

Query values passed via `queries` are URL-encoded. Note that `queries` is an
`IDictionary<string,string>`, so a key can appear only once — this client cannot emit repeated query
parameters such as `?id=1&id=2`.

### Lifetime and `IHttpClientFactory`

Every request calls `IHttpClientFactory.CreateClient()`, uses the resulting `HttpClient` inside a
`using` block, and disposes it when the request completes. The factory is therefore expected to hand
out a **fresh `HttpClient` per call** over a pooled, non-disposed handler — which is exactly what the
standard `Microsoft.Extensions.Http` factory does. Do not supply a factory that caches and returns one
`HttpClient` instance: the second request will fail with `ObjectDisposedException`.

If the `HttpClient` returned by the factory has no `BaseAddress` set, the client assigns its own.

### Building typed clients

`ApiClient` — a thin abstract base for hand-written API wrappers — and its matching factory contract
`IApiClientFactory<TClient>` come from `Pug.HttpApiClient.Common`, so they are available to any
consumer of this package:

```csharp
public class WidgetApiClient : ApiClient
{
    public WidgetApiClient( IHttpApiClient httpClient ) : base( httpClient ) { }

    public Task<Widget> GetWidgetAsync( string id ) =>
        HttpClient.GetAsync<Widget>( $"widgets/{id}" );   // HttpClient is the protected IHttpApiClient
}
```

---

## Decorators: `IHttpClientDecorator` vs `IHttpRequestMessageDecorator`

Both interfaces exist to inject cross-cutting request data. They differ in **what they decorate** and
**how often they run**.

```csharp
public interface IHttpClientDecorator
{
    void Decorate( DecorationContext context );
    Task DecorateAsync( DecorationContext context );
}

public interface IHttpRequestMessageDecorator
{
    void Decorate( MessageDecorationContext context );
    Task DecorateAsync( MessageDecorationContext context );
}
```

| | `IHttpClientDecorator` | `IHttpRequestMessageDecorator` |
| --- | --- | --- |
| Decorates | `HttpClient.DefaultRequestHeaders` | the individual `HttpRequestMessage` |
| Context type | `DecorationContext` | `MessageDecorationContext` (derives from `DecorationContext`) |
| Can set headers | yes, via `context.RequestHeaders` | yes, via `context.RequestHeaders` |
| Can set URL queries | no | yes, via `context.UrlQueries` |
| Runs | when the client for a request is created | for every request, after the client is created |
| Use for | values that are constant for the client's lifetime | values that must be recomputed per request |

Both interfaces declare a synchronous `Decorate` and an asynchronous `DecorateAsync`, but
**`HttpApiClient` only ever calls `DecorateAsync`**. Implement `Decorate` for callers who want to run
your decorator directly; put the real work where `DecorateAsync` will reach it. The usual pattern is to
implement `Decorate` and have `DecorateAsync` call it and return `Task.CompletedTask`, or — where the
work is genuinely asynchronous, such as fetching a token — implement `DecorateAsync` properly and have
`Decorate` block or throw.

### When to use which

**Use `IHttpClientDecorator`** when the value does not change between requests and does not need I/O
to produce:

- a static `User-Agent`, `X-Api-Version` or product identification header
- a long-lived API key read from configuration
- a tenant or environment identifier fixed for the life of the client

**Use `IHttpRequestMessageDecorator`** when the value is per-request, time-sensitive, or requires
asynchronous work:

- **all authentication** — `Authorization` is per-request by nature, and tokens expire
- a correlation / request ID generated per call
- a timestamp, nonce, or request signature
- anything that needs to add a **URL query parameter**, which only this interface can do

In practice: reach for `IHttpRequestMessageDecorator` unless you specifically want the value bound to
the client rather than the request. The library's own authentication decorators are all message
decorators.

### Ordering and precedence

Decorators run in the order of the collection you supply. Message decorators run **before** the
`headers` dictionary passed to the verb method is applied — and that dictionary *replaces* any header
of the same name (the client removes then re-adds it). An explicit per-call header therefore always
wins over a decorator-supplied one.

> **Caveat — multiple query-contributing decorators.** If more than one message decorator sets
> `context.UrlQueries`, only the **last** one's queries reach the URL; each decorator's queries are
> unioned with the caller's original queries, not accumulated across decorators. This is a known
> divergence documented in the source and pinned by a test; it is safe as long as at most one decorator
> contributes queries. Header-contributing decorators are unaffected.

---

## Authentication decorators

Both shipped authentication helpers are `IHttpRequestMessageDecorator` implementations, because they
set the `Authorization` header, which belongs to the request rather than the client.

### `AuthorizationHeaderDecorator`

The general-purpose one. It sets `Authorization: <type> <value>` from the scheme and parameter you
give it:

```csharp
public AuthorizationHeaderDecorator( string type, string value );
```

Both arguments must be non-null and non-whitespace, or the constructor throws `ArgumentException`.

Use it when you have a credential you can express as a scheme plus an already-encoded parameter, and
that credential does not change over the client's lifetime:

```csharp
// Authorization: Bearer eyJhbGciOi...
IHttpRequestMessageDecorator bearer =
        new AuthorizationHeaderDecorator( "Bearer", staticApiToken );

// Authorization: ApiKey 8f14e45fceea167a
IHttpRequestMessageDecorator apiKey =
        new AuthorizationHeaderDecorator( "ApiKey", key );
```

The class is `virtual`, so it is also the natural base class for a decorator whose credential *is*
dynamic — derive from it and override `DecorateAsync`. That is precisely how the OAuth2 package's
`AccessTokenMessageDecorator` works: it resolves a fresh access token per request and sets the header
itself.

Because the value is captured in the constructor, do **not** use `AuthorizationHeaderDecorator`
directly for expiring tokens — a client built with one will keep sending the same token after it
expires.

### `BasicAuthenticationMessageDecorator`

A sealed convenience subclass of `AuthorizationHeaderDecorator` for HTTP Basic authentication:

```csharp
public BasicAuthenticationMessageDecorator( string username, string password );
```

It performs the RFC 7617 encoding for you: it joins the credentials as `username:password`, encodes
them as ISO-8859-1 bytes, and Base64s the result — producing `Authorization: Basic dXNlcjpwYXNz`.

Use it whenever the API expects Basic auth. Prefer it over hand-rolling
`new AuthorizationHeaderDecorator( "Basic", Convert.ToBase64String( ... ) )`, which commonly gets the
encoding wrong: `Encoding.UTF8` is not the correct header encoding for non-ASCII credentials, and the
`Helpers.HttpBase64Encode` used internally handles that. Note the corollary — because the header
charset is ISO-8859-1, credentials containing characters outside Latin-1 cannot be transmitted
faithfully.

```csharp
IHttpRequestMessageDecorator basic =
        new BasicAuthenticationMessageDecorator( "service-account", password );
```

**Choosing between them:** if the scheme is `Basic`, use `BasicAuthenticationMessageDecorator`. For any
other fixed scheme-and-value credential, use `AuthorizationHeaderDecorator`. For credentials that
expire or must be fetched, derive from `AuthorizationHeaderDecorator` or use the OAuth2 package.

---

## JSON extensions

`Pug.HttpApiClient.Json.IHttpApiClientJsonExtensions` extends `IHttpApiClient` with generic methods
that serialize the request body, set the `application/json` media type and `Content-Type`, and
deserialize the response.

```csharp
using Pug.HttpApiClient.Json;
```

### Methods

| Method | Body sent | Returns |
| --- | --- | --- |
| `GetAsync<T>( path, headers, queries, options )` | — | `T`, deserialized from the response |
| `PostAsync<TContent>( path, content, headers, queries )` | `TContent` as JSON | raw `HttpResponseMessage` |
| `PostAsync<TContent,TResult>( path, content, headers, queries, options )` | `TContent` as JSON | `TResult`, deserialized |
| `PutAsync<TContent>( path, content, headers, queries )` | `TContent` as JSON | raw `HttpResponseMessage` |
| `PutAsync<TContent,TResult>( path, content, headers, queries, options )` | `TContent` as JSON | `TResult`, deserialized |
| `PatchAsync<TContent>( path, content, headers, queries )` | `TContent` as JSON | raw `HttpResponseMessage` |
| `PatchAsync<TContent,TResult>( path, content, headers, queries, options )` | `TContent` as JSON | `TResult`, deserialized |

`headers` and `queries` are optional and default to null. The single-type-argument overloads
(`PostAsync<TContent>` and friends) are for endpoints that return no body worth deserializing — a 201
with a `Location` header, or a 204. They always use the default serializer settings; only the
two-type-argument overloads and `GetAsync<T>` accept a per-call serializer argument.

There is no JSON extension for `DELETE`; call `IHttpApiClient.DeleteAsync` directly.

```csharp
using Pug.HttpApiClient.Json;

// GET /v2/widgets/42  ->  Widget
Widget widget = await client.GetAsync<Widget>( "widgets/42" );

// GET /v2/widgets?status=active  ->  IEnumerable<Widget>
IEnumerable<Widget> active = await client.GetAsync<IEnumerable<Widget>>(
        "widgets",
        queries: new Dictionary<string, string> { [ "status" ] = "active" } );

// POST /v2/widgets  with a JSON body, reading the created resource back
Widget created = await client.PostAsync<CreateWidget, Widget>(
        "widgets", new CreateWidget { Name = "Sprocket" } );

// POST /v2/widgets  where the response body is irrelevant
HttpResponseMessage response = await client.PostAsync( "widgets", new CreateWidget { Name = "Cog" } );
string location = response.Headers.Location?.ToString();
```

### Serializer configuration

The serializer type depends on the target framework, and so does the configuration API:

**`net5.0` and later, `netcoreapp3.1` — System.Text.Json**

```csharp
JsonSerializerOptions Current = IHttpApiClientJsonExtensions.DefaultJsonSerializerOptions;

// extension method on IHttpApiClient
client.SetJsonSerializerOptions( new JsonSerializerOptions { PropertyNameCaseInsensitive = true } );
```

The default options have `PropertyNameCaseInsensitive = true`.

> **Caveat.** `SetJsonSerializerOptions` is written as an extension method on `IHttpApiClient`, but the
> receiver is ignored — it assigns a **static** field. Calling it on one client changes JSON
> serialization for *every* client in the process. This is a deliberate, documented divergence kept for
> binary compatibility. Configure it once at startup; do not use it to give two clients different
> serialization. To vary serialization per call, pass the optional `jsonSerializerOptions` argument to
> the individual method instead.

**`netstandard2.0` and `netcoreapp2.1` — Newtonsoft.Json**

```csharp
JsonSerializerSettings current = IHttpApiClientJsonExtensions.DefaultJsonSerializerSettings;

// plain static — no receiver
IHttpApiClientJsonExtensions.SetJsonSerializerSettings( new JsonSerializerSettings { ... } );
```

Per-call overrides use a `jsonSerializerSettings` argument in place of `jsonSerializerOptions`. If you
multi-target across this boundary, guard the configuration call with `#if NETSTANDARD || NETCOREAPP2_1`
— the two shapes are not source-compatible.

---

## Error handling

`HttpApiClient` calls `EnsureSuccessResponse` after every request. Successful statuses are returned
untouched; unsuccessful ones are mapped to exceptions:

| Status | Exception |
| --- | --- |
| 400 Bad Request | `HttpApiRequestException` |
| 401 Unauthorized | `System.Security.Authentication.AuthenticationException` |
| 403 Forbidden | `Pug.AuthorizationException` (from `Pug.Core`), message = reason phrase |
| 404 Not Found | `UnknownResourceException` |
| 405 Method Not Allowed | `HttpApiRequestException` with an `InvalidOperationException` inner |
| 409 Conflict | `HttpApiRequestException` |
| 410 Gone | `UnknownResourceException` |
| 423 Locked | `HttpApiRequestException` with an `InvalidOperationException` inner |
| 500 Internal Server Error | `InternalServerErrorException` |
| 501 Not Implemented | `HttpApiRequestException` with a `NotImplementedException` inner |
| 502 Bad Gateway | `HttpApiRequestException` |
| 507 Insufficient Storage | `InternalServerErrorException` |

`UnknownResourceException` and `InternalServerErrorException` both derive from
`HttpApiRequestException`, which carries `ResponseStatusCode`, `ResponseStatusReason` and the response
body as `ResponseMessage`. `Pug.AuthorizationException` and `AuthenticationException` do **not** derive
from it — catch them separately.

Statuses not in the table (for example 402, 429, or any 3xx that was not followed) fall through
unmapped: the `HttpResponseMessage` is returned as-is and `IsSuccessStatusCode` is false. If you call
one of the deserializing JSON extensions, that response is then rejected with a plain
`HttpApiRequestException`; if you call `IHttpApiClient` directly, check the status yourself.

On `netstandard2.0` the 423 and 507 cases are compiled out, because `HttpStatusCode.Locked` and
`HttpStatusCode.InsufficientStorage` do not exist there. Those statuses fall through unmapped instead.

`EnsureSuccessResponse` is `protected virtual`. Override it in a subclass when you speak a protocol
that assigns its own meaning to 4xx responses and you need the raw `HttpResponseMessage`:

```csharp
public class LenientApiClient : HttpApiClient
{
    public LenientApiClient( string baseUrl, IHttpClientFactory factory ) : base( baseUrl, factory ) { }

    protected override void EnsureSuccessResponse( HttpRequestMessage request, HttpResponseMessage response )
    {
        // 404 is a meaningful "not found" answer for this API, not an error.
        if( response.StatusCode == HttpStatusCode.NotFound )
            return;

        base.EnsureSuccessResponse( request, response );
    }
}
```

---

## Worked example

The example below builds a client for a fictional inventory API that requires **Basic authentication**
and a set of **custom client-wide headers**, then makes JSON calls through it.

```csharp
using System;
using System.Collections.Generic;
using System.Net.Http;
using System.Threading.Tasks;
using Microsoft.Extensions.DependencyInjection;
using Pug.HttpApiClient;
using Pug.HttpApiClient.Json;

namespace Example.Inventory
{
	/// <summary>
	/// A custom <see cref="IHttpClientDecorator"/> that stamps every request with the calling
	/// application's identity.
	///
	/// This is a CLIENT decorator rather than a MESSAGE decorator because the values are fixed for the
	/// life of the client: the product name and version do not change between requests, and producing
	/// them needs no I/O. Putting them on the HttpClient's DefaultRequestHeaders means they are applied
	/// once when the client is created, not recomputed on every call.
	///
	/// If any of these values had to vary per request - a correlation ID, a timestamp, a signature -
	/// or had to be fetched asynchronously, it would belong in an IHttpRequestMessageDecorator instead.
	/// A client decorator also cannot contribute URL query parameters; only a message decorator can.
	/// </summary>
	public sealed class ApplicationIdentityDecorator : IHttpClientDecorator
	{
		private readonly string _applicationName;
		private readonly string _applicationVersion;
		private readonly string _environment;

		public ApplicationIdentityDecorator( string applicationName, string applicationVersion, string environment )
		{
			_applicationName = applicationName ?? throw new ArgumentNullException( nameof(applicationName) );
			_applicationVersion = applicationVersion ?? throw new ArgumentNullException( nameof(applicationVersion) );
			_environment = environment ?? throw new ArgumentNullException( nameof(environment) );
		}

		/// <summary>
		/// The synchronous entry point. HttpApiClient does not call this - it always calls
		/// <see cref="DecorateAsync"/> - but the interface declares it, and callers driving the
		/// decorator directly may use it. Keeping the real work here and delegating from
		/// DecorateAsync avoids the two paths drifting apart.
		/// </summary>
		/// <param name="context">
		/// Exposes the HttpClient's DefaultRequestHeaders as <see cref="DecorationContext.RequestHeaders"/>.
		/// </param>
		public void Decorate( DecorationContext context )
		{
			// User-Agent is a strongly-typed header on HttpRequestHeaders, so it has its own accessor.
			context.RequestHeaders.UserAgent.ParseAdd( $"{_applicationName}/{_applicationVersion}" );

			// Arbitrary custom headers go through Add(). Note that Add() APPENDS - it does not replace -
			// so a decorator should not be registered twice on the same client.
			context.RequestHeaders.Add( "X-Client-Application", _applicationName );
			context.RequestHeaders.Add( "X-Client-Environment", _environment );
		}

		/// <summary>
		/// The entry point HttpApiClient actually invokes, once per HttpClient creation.
		/// There is no asynchronous work to do here, so this simply delegates and completes.
		/// </summary>
		public Task DecorateAsync( DecorationContext context )
		{
			Decorate( context );

			return Task.CompletedTask;
		}
	}

	public sealed class InventoryItem
	{
		public string Id { get; set; }
		public string Name { get; set; }
		public int QuantityOnHand { get; set; }
	}

	public sealed class StockAdjustment
	{
		public int Delta { get; set; }
		public string Reason { get; set; }
	}

	public static class InventoryClientExample
	{
		public static async Task RunAsync( IServiceProvider serviceProvider )
		{
			// HttpApiClient creates - and disposes - one HttpClient per request, so it needs a factory
			// that hands out a fresh client each time over a pooled handler. The standard
			// Microsoft.Extensions.Http factory does exactly that. Never pass a factory that caches and
			// returns a single HttpClient instance: the second request would throw ObjectDisposedException.
			IHttpClientFactory httpClientFactory = serviceProvider.GetRequiredService<IHttpClientFactory>();

			// Client-wide concerns: applied once per HttpClient, to DefaultRequestHeaders.
			IHttpClientDecorator[] clientDecorators =
			{
				new ApplicationIdentityDecorator( "WarehouseConsole", "3.1.0", "production" )
			};

			// Per-request concerns: applied to each HttpRequestMessage.
			//
			// Authentication belongs here rather than in a client decorator. Authorization is a
			// per-request header by nature, and this keeps the credential attached to the request even
			// when the underlying HttpClient is recycled.
			//
			// BasicAuthenticationMessageDecorator is a sealed subclass of AuthorizationHeaderDecorator
			// specialised for HTTP Basic. It does the RFC 7617 encoding for us: it joins the values as
			// "username:password", encodes that as ISO-8859-1 - the correct HTTP header charset, NOT
			// UTF-8 - and Base64s the result, producing:
			//
			//     Authorization: Basic d2FyZWhvdXNlLXN2YzpzM2NyZXQ=
			//
			// Had this API used a different scheme with a fixed credential, we would use the base class
			// directly - new AuthorizationHeaderDecorator( "ApiKey", key ) - and for an EXPIRING token we
			// would derive from AuthorizationHeaderDecorator and override DecorateAsync (or use the
			// Pug.HttpApiClient.OAuth2 package), since the constructor-captured value would otherwise go
			// stale.
			IHttpRequestMessageDecorator[] messageDecorators =
			{
				new BasicAuthenticationMessageDecorator( "warehouse-svc", "s3cret" )
			};

			// The base URL is split into BaseAddress ("https://inventory.example.com") and
			// BasePath ("/api/v2"). Every path passed to a verb method is appended to BasePath, so
			// "items/A-100" below resolves to https://inventory.example.com/api/v2/items/A-100.
			IHttpApiClient client = new HttpApiClient(
					"https://inventory.example.com/api/v2",
					httpClientFactory,
					clientDecorators,
					messageDecorators );

			// Decorators fire on this call: the HttpClient is created and passed through
			// ApplicationIdentityDecorator, then the HttpRequestMessage is passed through
			// BasicAuthenticationMessageDecorator. The wire request carries User-Agent,
			// X-Client-Application, X-Client-Environment and Authorization without the call site
			// mentioning any of them.
			//
			// GetAsync<T> is a JSON extension from the Pug.HttpApiClient.Json namespace: it sets the
			// application/json Accept header and deserializes the response body into InventoryItem.
			InventoryItem item = await client.GetAsync<InventoryItem>( "items/A-100" );

			Console.WriteLine( $"{item.Name}: {item.QuantityOnHand} on hand" );

			// A per-call header. Headers passed explicitly are applied AFTER the message decorators run
			// and REPLACE any decorator-supplied header of the same name, so an explicit "Authorization"
			// here would override the Basic credential - which is occasionally useful, and otherwise a
			// trap to be aware of.
			IEnumerable<InventoryItem> lowStock = await client.GetAsync<IEnumerable<InventoryItem>>(
					"items",
					headers: new Dictionary<string, string> { [ "X-Request-Id" ] = Guid.NewGuid().ToString() },
					queries: new Dictionary<string, string>
					{
						[ "belowReorderLevel" ] = "true",
						[ "warehouse" ] = "SYD-1"
					} );
			// -> GET https://inventory.example.com/api/v2/items?belowReorderLevel=true&warehouse=SYD-1
			//    Query keys and values are URL-encoded for you.

			foreach( InventoryItem lowStockItem in lowStock )
				Console.WriteLine( $"Reorder {lowStockItem.Id}" );

			// POST with a JSON request body and a JSON response body. The two-type-argument overload
			// serializes StockAdjustment, sends it, then deserializes the response into InventoryItem.
			InventoryItem adjusted = await client.PostAsync<StockAdjustment, InventoryItem>(
					"items/A-100/adjustments",
					new StockAdjustment { Delta = -3, Reason = "Damaged in transit" } );

			Console.WriteLine( $"{adjusted.Id} now at {adjusted.QuantityOnHand}" );

			// Where the response body is of no interest, the single-type-argument overload returns the
			// raw HttpResponseMessage instead - useful for reading a Location header or a 204.
			HttpResponseMessage created = await client.PostAsync(
					"items",
					new InventoryItem { Id = "B-200", Name = "Bearing", QuantityOnHand = 40 } );

			Console.WriteLine( $"Created at {created.Headers.Location}" );

			// DELETE has no JSON extension; call IHttpApiClient directly.
			await client.DeleteAsync( "items/B-200" );

			// Unsuccessful responses have already been turned into exceptions by the time control
			// returns, so failure handling is exception handling rather than status inspection.
			try
			{
				await client.GetAsync<InventoryItem>( "items/does-not-exist" );
			}
			catch( UnknownResourceException exception )
			{
				// 404 and 410 both land here. HttpApiRequestException - the base type - carries the
				// status code, the reason phrase and the response body.
				Console.WriteLine( $"Not found: {exception.ResponseStatusCode} {exception.ResponseStatusReason}" );
			}
			catch( Pug.AuthorizationException )
			{
				// 403. Note this does NOT derive from HttpApiRequestException, so it needs its own catch.
				Console.WriteLine( "Credentials are valid but lack permission for this resource." );
			}
			catch( System.Security.Authentication.AuthenticationException )
			{
				// 401 - the Basic credentials were rejected. Also not an HttpApiRequestException.
				Console.WriteLine( "Basic authentication failed." );
			}
		}
	}
}
```

---

## See also

`Pug.HttpApiClient.OAuth2` builds on this package's `IHttpRequestMessageDecorator` extension point,
supplying decorators that acquire and refresh tokens against an OAuth2 / OpenID Connect provider
(client credentials, refresh token, RFC 8693 token exchange). Use it in place of a hand-rolled
`AuthorizationHeaderDecorator` subclass whenever the credential is an expiring token — the decorators
drop into the same `messageDecorators` argument used throughout this document.
