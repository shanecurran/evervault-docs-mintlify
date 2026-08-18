# Source: https://docs.evervault.com/sdks/php

# PHP

PHP

[GitHub](https://github.com/evervault/evervault-php)

Encrypting/Decrypting data with our backend SDKs may expose you to greater compliance burden because your server needs to handle plaintext data. Instead, we recommend using [Relay](https://docs.evervault.com/relay) or our [Client-Side SDKs](https://docs.evervault.com/sdks) to encrypt data.

## [Getting started](https://docs.evervault.com/sdks/php#getting-started)

---

### [Dependencies](https://docs.evervault.com/sdks/php#dependencies)

---

The Evervault SDK requires PHP 7.1.0 or later.

The bindings also require the following extensions; `openssl`, `curl`, `json`, and `mbstring`.

If you install the bindings using Composer, these should automatically be installed. Otherwise, ensure that the extensions are available on your system.

### [Install the SDK](https://docs.evervault.com/sdks/php#install-the-sdk)

---

Our PHP SDK is distributed via [Composer](https://getcomposer.org/), or it can be installed manually.

ComposerManual

You can install the Evervault PHP bindings using Composer. Simply run the following command:

```bash
1$ composer require evervault/evervault-php
```

Then to use the bindings, use Composer's autoload:

```php
1require_once 'vendor/autoload.php';
```

### [Initialize the SDK](https://docs.evervault.com/sdks/php#initialize-the-sdk)

---

The SDK needs to be initialized with an App's ID and API key. If you don't have one yet, you can get one by creating an App in the [Evervault Dashboard](https://app.evervault.com).

```php
1<?php
2use \Evervault\Evervault;
3
4$evervault = new Evervault('<APP_ID>', '<API_KEY>');
```

### [Encrypt a string](https://docs.evervault.com/sdks/php#encrypt-a-string)

---

Now that the SDK is initialized, we can encrypt a string.

```php
1$encrypted = $evervault->encrypt('Hello, world!');
```

## [Reference](https://docs.evervault.com/sdks/php#reference)

---

### [encrypt()](https://docs.evervault.com/sdks/php#encrypt)

---

Encrypts data using [Evervault Encryption](https://docs.evervault.com/developers/evervault-encryption). Evervault Strings can be used across all of our products. To encrypt data using the PHP SDK, simply pass a string or array into the encrypt() method. The encrypted data can be stored in your database as normal and can be used with any of Evervault’s other services.

```php
1<?php
2$evervault = new Evervault('<APP_ID>', '<API_KEY>');
3
4$encrypted = $evervault->encrypt('Alice');
5
6echo $encrypted;
```

#### Parameters

- **data**Required`string | array`

 The data to encrypt.

### [decrypt()](https://docs.evervault.com/sdks/php#decrypt)

---

Decrypts the data previously encrypted with the `encrypt()` function or through [Relay](https://docs.evervault.com/relay). An API key with the `decrypt` permission must be used to perform this operation.

```php
1$decrypted = $evervault->decrypt($encrypted)
```

#### Parameters

- **data**Required`string | array`

 The data to decrypt.

#### PCI Compliance

Decrypting data with our backend SDKs is not available if you are part of the PCI or HIPAA compliance use cases. Instead you can:

- Use [Relay](https://docs.evervault.com/relay) to decrypt data before it reaches third-party services.
- Use [Functions](https://docs.evervault.com/functions) or [Enclaves](https://docs.evervault.com/enclaves) to process encrypted data.

### [createClientsideDecryptToken()](https://docs.evervault.com/sdks/php#createclientsidedecrypttoken)

---

Client Side Decrypt Tokens are versatile and short-lived tokens that frontend applications can utilise to decrypt data previously encrypted through Evervault. Client Side Decrypt Tokens are restricted to specific payloads.

By default, a Client Side Decrypt Token will live for 5 minutes into the future. The maximum time to live of the token is 10 minutes into the future.

```php
1<?php
2$evervault = new Evervault('<APP_ID>', '<API_KEY>');
3$encrypted = $evervault->encrypt('Alice');
4$timeInFiveMinutes = time() + 5*60;
5
6$token = $evervault->createClientSideDecryptToken($encrypted, $timeInFiveMinutes);
```

#### Parameters

- **payload**Required`string | array`

 The payload containing encrypted data that the token will be used to decrypt.

- **expiry**`int`

 The time the token will expire in Epoch seconds. Defaults to 5 minutes in the future.

### [run()](https://docs.evervault.com/sdks/php#run)

---

Lets you invoke an [Evervault Function](https://docs.evervault.com/functions) with a given payload.

```php
1<?php
2$evervault = new Evervault('<APP_ID>', '<API_KEY>');
3
4$encrypted = $evervault->encrypt('Alice');
5
6$result = $evervault->run(
7    'hello-function',
8    (object) [
9        'name' => 'Claude Shannon',
10        'ssn' => 'ev:encrypted_string'
11    ]
12);
```

#### Parameters

- **functionName**Required`string`

 The name of the function to invoke.

- **payload**Required`object`

 The payload to pass to the function.

The `run()` function returns an associative array. This array includes a unique run ID, the status of the execution denoted as success or failure, and, in cases of a successful run, the output generated by the function.

```json
1{
2  "id": "func_run_09413338da56",
3  "status": "success",
4  "result": {
5    "message": "Hello from a Function! It seems you have 14 letters in your name",
6    "name": "ev:RFVC:TTLHY04oVJlBuvPx:A7MeNriTKFES0Djl9uKaPvHCAn9PjSfOHu7tswXFCHF9:jwYKE13o3iQlr6Dn/DRk80XpNOGb:$"
7  }
8}
```

### [createRunToken()](https://docs.evervault.com/sdks/php#createruntoken)

---

Creates a single use, time bound token (5 minutes) for invoking an [Evervault Function](https://docs.evervault.com/functions) with a given payload. If the payload is an empty object, the Run Token will be valid for any payload. Run Tokens can be used to invoke an Evervault Function client-side without providing a sensitive API Key.

```php
1<?php
2$evervault = new Evervault('<APP_ID>', '<API_KEY>');
3
4$runToken = $evervault->createRunToken(
5    'hello-function',
6    (object) [
7        'name' => 'Claude Shannon',
8        'ssn' => 'ev:encrypted_string'
9    ]
10);
11
12var_dump($runToken);
```

#### Parameters

- **functionName**Required`string`

 The name of the function to invoke.

- **payload**Required`object`

 Payload that the token can be used with.

When you create a Run Token, the SDK will return a JSON object **containing** your token which can then be passed to your client-side application.

```json
1{
2  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsInZlciI6IjAuMCJ9.eyJhcHBVdWlkIjoiYXBwX2RmZGE3MmUwMTZiMCIsImZ1bmN0aW9uTmFtZSI6ImhlbGxvLWNhZ2UtdGFsbC13YWxscy10cmF2ZWwiLCJydW5JZCI6IjRiMjhmMzNlLWU3NjYtNDI2OC1iNmY2LTUyYzZkM2VmMGQzYyIsImV4cCI6MTY2Nzg3Njc2Nn0.gCiFw7UJ8gjZfeXNEaqX4H1Y9HBX9avjioZ4yDU8PTtmGT4QTzVOhnDV46v_yyXLxpO1BgzoBRpYbLciiW1_QXSLmx6cCuJy4vHUZwssHT13vB7AXIl_88Ab5R7w9vpOQIDoCjhPVWJsolwUiiGh_5yE4wGv6WPTIfSv249_hpJLMz3AAffXUckiLPxFporY73KXtTANQH_zniivB91KdBnyGhle7gTs1EXWLqpdMIrqOz9cmoXU31DGd-AgeMzM082s_XtdCFq7FNLLtg6Nx8Mx8Bjl0cKV41R-jbTpHSXxutLX-PSDmWn5wSqDhlQoEWdTLsoS6xp7qhZ2urYyYg"
3}
```

Run Tokens can then be used to authenticate Function runs from the client-side.

```javascript
1fetch("https://api.evervault.com/functions/[function-name]/runs", {
2  method: "POST",
3  headers: {
4    "Content-Type": "application/json",
5    Authorization: `RunToken [run-token]`,
6  },
7  body: JSON.stringify({
8    payload: {
9      ssn: "encrypted_string",
10    },
11  }),
12});
```

The payload used to invoke your Function must be identical to the payload used to create the Run Token.

### [enableOutboundRelay()](https://docs.evervault.com/sdks/php#enableoutboundrelay)

---

Configures your application to proxy HTTP requests using [Relay](https://docs.evervault.com/relay) for any requests to Relay destinations sent using the cURL handler provided.

Relay must be enabled for a `CurlHandle` after the destination URL has been set, and before `curl_exec()` is called.

```php
1<?php
2$evervault = new Evervault('<APP_ID>', '<API_KEY>');
3
4$curlHandler = curl_init();
5
6curl_setopt($ch, CURLOPT_URL, 'https://example.com');
7$evervault->enableOutboundRelay($curlHandler);
8
9$response = curl_exec($ch);
10curl_close($ch);
```

#### Parameters

- **curlHandler**Required`CurlHandle`

 If the destination URL has been added as an Relay destination in the Evervault Dashboard, any requests sent to this destination using the `CurlHandle` provided will be proxied through Relay.