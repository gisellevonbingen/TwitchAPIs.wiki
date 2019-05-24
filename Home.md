## Requires ##

* Newtonsoft.Json.dll

## Setting ##

```C#
var api = new TwitchAPI();
api.ClientId = "<Client-Id>";
api.AccessToken = "<AccessToken>";
```

## Client-Id ##

Need at send request.

Bring from your application dashboard.

[https://dev.twitch.tv/docs/api/#step-1-setup](https://dev.twitch.tv/docs/api/#step-1-setup)

## AccessToken ##

OAuth Access Token.

Set when some requests require 'scope'

[https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/](https://dev.twitch.tv/docs/authentication/getting-tokens-oauth/)