Current Version: **v4**

## Requests
All requests are made on a specific API resource:

<pre><code>[protocol]://[base URL]/[api version]/[resource]</code></pre>

As in:

<pre><code>https://api.social-inertia.com/v4/[resource]</code></pre>

## Protocol

All requests must be sent over <code>https</code> and will be rejected if they are not.

## Content Type

The body of POST and PUT requests, including any relevant parameters, can be formatted as URL-encoded form data or Javascript Object Notation (JSON). The format is specified in the Content-Type HTTP header of a request.

The API assumes that the body of a request is URL-encoded form data unless a Content-Type header is specified. The following Content-Type headers are accepted:

<center><div>
<table>
<thead><tr><th>Format</th>
<th>MIME Type</th></tr></thead>
<tbody>
<tr><td>URL-encoded form data</td><td>application/x-www-form-urlencoded</td></tr>
<tr><td>JSON</td><td>application/json</td></tr>
</tbody></table>
</div></center>

## Return Content Type

Multiple return data formats are supported, including XML, JSON, sample HTML and serialized PHP. The desired return format can be specified as a parameter in the request, either as a URL segment or GET variable.

For example, to get JSON data returned:

<pre><code>http://api.social-inertia.com/[API Version]/channels.json
http://api.social-inertia.com/[API Version]channels?format=json</code></pre>

However, the recommend approach is using the HTTP Accept header:

<pre><code>$ curl -H "Accept: application/json" http://api.social-inertia.com/[...]</code></pre>

## Request Validation

All API requests require 1) a valid appKey, which identifies your service/app, and 2) an apiKey or accessToken. Requests for protected resources must always be accompanied by these valid credentials. Several API functions, such as authentication functions, are accessible without an apiKey or accessToken, but still require a valid <code>appKey</code>.

### API Key

See [Authentication](Authentication) for more information about API keys.

## API Functions

[API functions](functions)

## API Tutorials

For sample API functions, see: [API Tutorials](wiki/API-Tutorials).