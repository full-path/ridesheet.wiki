## Introduction

RideSheet is a specially designed Google Sheet, combined with a set of programming scripts, all of which are included in this GitHub repository.

RideSheet is intended to address the need for a simple, very low-cost tool that:
* Supports the scheduling requirements of rural, highly rural, and frontier communities and very small transit providers; and
* Is also capable of exchanging trip data with another transportation agency in a streamlined and secure manner. 

Although RideSheet was developed in the context of a single county, these operational needs and challenges are faced by agencies in small communities throughout the United States.

## Glossary

**API**: The RideSheet API, or application programming interface, which is exposed by Google Workspace to support integration with other RideSheet documents or third-party scheduling and dispatch tools.

**Endpoint**: A web URL provided by the API that provides a specific service or resource.

**HMAC**: A cryptographic method of constructing a message in such a way that both the authenticity of the message and the identity of the sender can be determined from the message itself. (A technical explanation of Amazon’s HMAC implementation is [here](http://www.thebuzzmedia.com/designing-a-secure-rest-api-without-oauth-authentication/).)

**JSON**: JavaScript Object Notation: a text-based open standard designed for human-readable data interchange. JSON format is used by the API for all data input and output.

**Nonce**: A nonce is a random, non-repeating value used to add security to a communications session. The purpose of the nonce is to prevent cryptographic replay attacks, where a “man in the middle” records a message and replays it to impersonate the original sender.

**Private key**: A sequence of alphanumeric characters assigned to each provider, used in the construction of HMAC digests for authenticating message integrity and identity. It does not necessarily need to be unique, and should never be transmitted in plain text.

**Provider**: A ride service company.

**Public key**: A unique sequence of alphanumeric characters assigned to each provider that is intended to be transmitted in plain text.

**Web Service**: See **API**.

## Authorization & Authentication

All requests to the API should be made over secure HTTPS connections. This should not be difficult, as Google Workspace only allows HTTPS for those developing web apps on the platform.

The API provides a stateless method for authenticating that all requests are from valid endpoints by using HMAC digests as signatures. In order to facilitate this, each provider will be issued both a public API key and a private key for use in constructing requests to API endpoints.

### Minimum Required Parameters
Unless otherwise noted, all requests to the API must include at least these four request parameters:
* **api_key**: The provider’s unique API Key.
* **timestamp**: A valid date and time string, representing the exact time of the request, in [XML Schema 2 format](http://www.w3.org/TR/xmlschema-2/#dateTime). Ex: `2002-10-10T12:00:00-05:00`
* **nonce**: A randomly-generated value, unique to the provider within the last 30 days. There is no specific format required. The nonce can be a number or short string of characters.
* **hmac_digest**: An HMAC-SHA1 hexadecimal digest of the concatenation of the specified `{nonce}+':'+{timestamp}+':'+{jsonified_request_params}`, created using the provider’s private key. This is used to validate a request’s authenticity.

### Notes
* If the endpoint doesn’t require any other parameters, then just use an empty hash as the last part of the digest message.
* Each request should use a new nonce that is unique for the provider. Once a nonce has been sent, it should not be used again for at least 30 days. The current API does not enforce this, but future versions may do so.
* All timestamps will be compared in UTC, so adapters can send their timestamps in local time. The API will allow timestamps within a certain window of time to account for network latency and minor time discrepancies between servers.

### Example
Given a provider exists with an api_key of `foo` and a private_key of `bar`,
and the nonce `baz` is unique to the provider,
and the current local timestamp is `2020-12-05T13:14:00-0800`,
and an implementation of the HMAC generator has been written in Google Apps Script as:
```javascript
function generateHmacHexString(secret, nonce, timestamp, params) {
  try {
    let orderedParams = {}
    Object.keys(params).sort().forEach(key => {
      orderedParams[key] = params[key]
    })
    const value = [nonce, timestamp, JSON.stringify(orderedParams)].join(':')
    const sigAsByteArray = Utilities.computeHmacSignature(Utilities.MacAlgorithm.HMAC_SHA_256, value, secret)
    return byteArrayToHexString(sigAsByteArray)
  } catch(e) { console.log(e) }
}

function byteArrayToHexString(bytes) {
  try {
    return bytes.map(byte => {
      return ("0" + (byte & 0xFF).toString(16)).slice(-2)
    }).join('')
  } catch(e) { console.log(e) }
}
```
When an HTTP GET request is made to an API endpoint,
and the endpoint requires the additional parameters `abc=123&def=456`,
then the `generateHmacHexString` method would be called as:
```javascript
generateHmacHexString("bar", "baz", new Date("2020-12-05T13:14:00-0800"), {"abc":"123", "def":"456"})
```
and the method would return `69f702d37434ab658e5d80b7228ba08fbcbba1f8124cf6a7173216ccfcb58f0f`,
and the complete query string of the request would appear as follows:
```
abc=123&def=456&api_key=foo&signature=69f702d37434ab658e5d80b7228ba08fbcbba1f8124cf6a7173216ccfcb58f0f&nonce=baz&timestamp=2020-12-05T13%3A14%3A00-08%3A00
```

## Parameters
### Parameter Format
Since the API will interpret all received parameters as strings, and since the datatypes of the parameters you pass into the HMAC digest generator may affect the output, it is important that you specify all parameter values as strings when passing them into the digest generator. Example: `generateHmacHexString(..., {id: "1"})`

## URI Conventions
Google Workspace maintains tight control over URIs. Therefore all elements of the API must be conveyed through the query string.

### API Endpoint Version Control
The API is expected to evolve over time. In order to ensure that existing adapters do not break when new versions of the API are released, the API will be written in such a way as to provide versioned endpoints. Adapters should provide a way to specify which API version it will be making requests to. Older versions of the API will be supported for a specific amount of time in order to allow adapters to be upgraded. (This will also allow for adapters to be pointed at testing endpoints.)

**The current version of the API is v1.** The parameter `version` is a required query string parameter for all API calls, e.g. `?[...]&version=v1`

### Path Parameters

### HTTP Methods
The API follows REST conventions as explained at [https://en.wikipedia.org/wiki/Representational_state_transfer#RESTful_web_APIs](https://en.wikipedia.org/wiki/Representational_state_transfer#RESTful_web_APIs). Some API endpoints will share the same URI but use a different HTTP/1.1 request method (see [http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html](http://www.w3.org/Protocols/rfc2616/rfc2616-sec9.html)). For example, a `GET` request may return a list of all trip tickets, whereas `POST` request may be used to create a new trip ticket. Each type of request will specify the appropriate method to use.


