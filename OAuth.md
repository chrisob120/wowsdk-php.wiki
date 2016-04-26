# OAuth #

The Blizzard API provides OAuth 2 authentication which allows for user's to login securely through Blizzard's application and return account information. After the user logs in, your application will receive a token for the user which will last 30 days. For more information, check out the Blizzard Developer site [here](https://dev.battle.net/docs/read/oauth).

## Example ##

In order to utilize OAuth with the WoW SDK, you will need to provide three different parameters when creating the OAuth object: API key, secret key, and a redirect URL for after the user has logged in. The third parameters must be a valid HTTPS (SSL-enabled) URL.

```php
use WowApi\Exceptions\OAuthException;
use WowApi\Util\Helper;
use WowApi\Auth\WowOAuth;
```

``` php
use WowApi\Client;
use WowApi\Request\Curl;

$request = new Curl();
$api = new Client();
$api->setRequest($request);
$api->authenticate('PUBLICKEY', 'PRIVATEKEY');
```