### Version 0.1.6
- Fixed date format problem on fetchOptionChain to use just date instead of date/time.
- Add FLATTEN to the OrderStrategyType enum.

### Version 0.1.5
- Fixed bug in fetchPrice history with candle dates not being populated.
- Deprecated custom Builder code in requests and replaced it with lombok annotation.
- Removed package wildcard imports. Caused a problem with lombok.
- Cleaned up reactive error handling.
- Fixed problem with callback redirect after refresh token refresh.
- Upgraded spring, lombok versions.

### Version 0.1.4
- Fixed problem with Account missing "otherFields". Schwab added a field and it broke deserialization.
- bumped project reactor test library version.

### Version 0.1.3
* access token refresh and retry on 401 NOT AUTHORIZED status.
* error processing for 404 NOT FOUND status.
* Handle 429 TOO MANY REQUESTS with up to 10 retries while increasing delays each time.
* added non-blocking fetch methods.
* deprecated blocking fetch methods.
* Unblocked refresh token and access token retrieval calls.
* Added tests for expired and invalid refresh code situations.
* Added debug level logging of all request and response json
* Validate the refresh token when getting an access token.
* Fixed bug with assetType being duplicated when serialized when placing orders
* Added Mono return type to order methods
* Allow any 2xx response code to be processed as successful

### Version 0.1.2
* Added happy path for all accounts and trading end points.

### Version 0.1.1
* Initial version with happy path market data end points.