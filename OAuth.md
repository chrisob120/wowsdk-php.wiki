# OAuth

The Blizzard API provides OAuth 2 authentication which allows for user's to login securely through Blizzard's application and return account information. After the user logs in, your application will receive a token for the user which will last 30 days. For more information, check out the Blizzard Developer site [here](https://dev.battle.net/docs/read/oauth).

### Using OAuth

In order to utilize OAuth with the WoW SDK, you will need to provide three different parameters when creating the OAuth object: API key, secret key, and a redirect URL for after the user has logged in. The third parameters must be a valid HTTPS (SSL-enabled) URL.

```php
use WowApi\Auth\WowOAuth;
use WowApi\Exceptions\OAuthException;
use WowApi\Util\Helper;

$oauth = new WowOAuth('your mashery api key', 'your secret key', 'https://example.com/return.php');
```

If the authentication process was successful, it will redirect the user back to your return URL with a code appended to the end of it. This code will allow the the application to then receive the OAuth token.

```php
try {
    $response = $oauth->getAccessToken($_GET['code']);
    Helper::print_rci($response);
} catch (OAuthException $ex) {
    echo $ex->getError();
}
```

For a full OAuth example, check out the [Examples](https://github.com/chrisob120/wowsdk-php/wiki/Examples) page.