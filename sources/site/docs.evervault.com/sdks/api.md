# Source: https://docs.evervault.com/sdks/api

# [API Reference](https://docs.evervault.com/api#introduction)

The Evervault API allows developers to interact programmatically with their Evervault apps using HTTP requests. The Evervault API is built around [REST](http://en.wikipedia.org/wiki/Representational_State_Transfer).

The API has predictable resource-oriented URLs, returns JSON-encoded responses, and uses standard HTTP response codes, authentication, and verbs.

## [Authentication](https://docs.evervault.com/api#authentication)

The Evervault API uses API keys to authenticate requests. You can view and manage your API keys in the App Settings section of the [Evervault dashboard](https://app.evervault.com).

API keys are sensitive and should always be kept secret. You should not store API keys in publically accessible code such as public GitHub repositories or client-side code.

Requests are authenticated via [HTTP Basic Auth](http://en.wikipedia.org/wiki/Basic_access_authentication). Provide your app ID as the basic auth username and your API key as the password.

If you are handling the Authorization header yourself, you will need to base64 encode the app ID and API key before sending the request:

1. Combine the app ID and API key into a single string separated by a colon. e.g `app_123:api_key_123`
2. Base64 encode the combined string.
3. Use the base64 encoded string as the value of the Authorization header. `Authorization: Basic YXBwXzUyMzQ6...`

All requests to the Evervault API must authenticated and made over https.

## [Errors](https://docs.evervault.com/api#errors)

Evervault uses conventional HTTP response codes to indicate the success or failure of an API request. Codes in the `2xx` range indicate success. Codes in the `4xx` range indicate the request has failed. Codes in the `5xx` range indicate an error with Evervault's servers.

Errors returned from the API follow the [Problem JSON](https://datatracker.ietf.org/doc/html/rfc7807) spec and will be returned as JSON with a Content-Type of `application/problem+json`.

### Attributes

- **code**

 A short unique code for the returned error. This can be used for handling errors programatically.

- **title**

 A human-readable summary of the error.

- **status**

 The HTTP status code.

- **detail**

 A human-readable explanation of the problem that has occurred.

## [Encrypt](https://docs.evervault.com/api#encrypt)

The encrypt endpoint can be used to encrypt the values of a JSON object, or file. When encrypting the values of a JSON object the `Content-Type` header should be set to `application/json`, when encrypting files it should be set to `application/octet-stream`.

### Request Body

The JSON value to be encrypted. This can be any valid JSON value: Dictionaries, Arrays, Numbers, Boolean or Strings (strings should be enclosed in double quotes).

Type

`object | array | string | number | boolean`

### Response Body

The encrypted JSON value.

Type

`object | array | string`

## [Decrypt](https://docs.evervault.com/api#decrypt)

The decrypt endpoint can be used to decrypt the values of a JSON object, or file. When decrypting the values of a JSON object the `Content-Type` header should be set to `application/json`, when decrypting files it should be set to `application/octet-stream`.

### Request Body

The JSON value to be decrypted. This can be any valid JSON value: Dictionaries, Arrays or Strings (strings should be enclosed in double quotes). Non-encrypted values are returned unaltered.

Type

`object | array | string`

### Response Body

The decrypted JSON value.

Type

`object | array | string | number | boolean`

## [Fingerprint](https://docs.evervault.com/api#fingerprint)

Generate a fingerprint for an encrypted value and retrieve metadata such as the time of encryption, the type of data, the data role and category-specific metadata (e.g., card metadata) without accessing the plaintext value.

### Request Body

- **token**Required`string`

 The encrypted data to be fingerprinted.

### Response Body

- **type**`string`

 The type of the encrypted value.

 Supported values

 `"integer"`

 `"float"`

 `"boolean"`

 `"string"`

- **category**`string`

 The category or specific nature of the encrypted value.

 Supported values

 `"card-number"`

- **encryptedAt**`number`

 The date and time when the value was encrypted. This is a Unix timestamp in milliseconds. This field is currently only populated for values encrypted with a Data Role.

- **role**`string`

 The data role of the encrypted value.

- **fingerprint**`string`

 A unique identifier for the encrypted value.

- **metadata**

 Further metadata about the encrypted value. Returns different information based on the category of the data.

 Show properties

 Card Metadata

 Only present if category is `card-number`

## [Functions](https://docs.evervault.com/api#functions)

Evervault [Functions](https://docs.evervault.com/functions) are secure serverless functions which allow you to process data encrypted by Evervault products. When you pass encrypted data to a Function, it is automatically decrypted. You can then process this data by running custom logic written in Node.js or Python as you usually would, but without ever handling it in plaintext on your infrastructure.

### Endpoints

- post/functions/:function\_name/runs

 [Run a Function](https://docs.evervault.com/api#createFunctionRun)

## [Run a Function](https://docs.evervault.com/api#createFunctionRun)

The Function run endpoint lets you invoke an [Evervault Function](https://docs.evervault.com/primitives/functions). The body of the request should contain a payload, the value of which will be decrypted and passed as an argument to the Function.

### Parameters

- **function\_name**Required`string`

 The name of the Function to be executed.

### Request Body

- **payload**Required`object`

 The data payload that the Function will use during its execution. Any encrypted values will be decrypted before being passed to the function.

- **async**`boolean`

 If you want your Function to run asynchronously and notify a callback URL, this can be set to `true` and the API will queue your Function run and return a `202` response code.

### Response Body

- **id**`string`

 A unique identifier representing this specific Function execution instance.

- **status**`string`

 The outcome of the Function execution.

 Supported values

 `"success"`

 The Function executed successfully

 `"failure"`

 The Function encountered an error

 `"scheduled"`

 The Function execution has been queued

- **result**`object`

 This field represents the output returned by the Function. This is provided only when the Function execution status is 'success'.

- **error**`object | null`

 This field details any error that occurred during Function execution. This is present only if the status is 'failure'.

 Show properties

 - **message**`string`

 A concise explanation of the error that occurred during Function execution.

 - **stack**`string`

 A trace detailing the sequence of events leading to the error, useful for debugging purposes.

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Function execution was triggered.

## [Client Tokens](https://docs.evervault.com/api#client-tokens)

Client-Side Tokens are short-lived tokens that can be used to perform actions from your frontend applications.

### Endpoints

- post/client-side-tokens

 [Create a Client Token](https://docs.evervault.com/api#create-client-side-token)

## [Create a Client Token](https://docs.evervault.com/api#create-client-side-token)

Client-Side Tokens are restricted to specific payloads. By default, a Client-Side Token will expire after 5 minutes. The maximum expiration time of a token is 10 minutes. When using the REST API, the expiry field must be in epoch milliseconds.

### Request Body

- **action**Required`string`

 The action that the token should permit

 Supported values

 `"api:decrypt"`

- **payload**`object`

 The payload that the token must be used with

- **expiry**`number`

 The expiry of the token in milliseconds format. Must be less than 10 minutes from now.

### Response Body

- **id**`string`

 The id of the token

- **token**`string`

 The token

- **expiry**`number`

 The expiry of the token in unix millis format

- **createdAt**`number`

 The creation time of the token in unix millis format

## [Relays](https://docs.evervault.com/api#relays)

Relay is a network proxy that can be configured to encrypt or decrypt sensitive data as it passes between a client and a destination server. Relay can be used with your own API or with third-party APIs. It is designed to be easy to use and requires minimal changes to your existing code.

### Endpoints

- post/relays

 [Create a Relay](https://docs.evervault.com/api#createRelay)

- get/relays

 [List all Relays](https://docs.evervault.com/api#listRelays)

- get/relays/:id

 [Retrieve a Relay](https://docs.evervault.com/api#fetchRelay)

- patch/relays/:id

 [Updates a Relay](https://docs.evervault.com/api#updateRelay)

- delete/relays/:id

 [Delete a Relay](https://docs.evervault.com/api#deleteRelay)

- post/relays/:relay\_id/custom-domains

 [Create a Custom Domain](https://docs.evervault.com/api#createCustomDomain)

- get/relays/:relay\_id/custom-domains

 [List all Custom Domains](https://docs.evervault.com/api#fetchCustomDomainsForRelay)

- get/relays/:relay\_id/custom-domains/:id

 [Retrieve a Custom Domain](https://docs.evervault.com/api#retrieveCustomDomain)

- delete/relays/:relay\_id/custom-domains/:id

 [Delete a Custom Domain](https://docs.evervault.com/api#deleteCustomDomain)

## [Create a Relay](https://docs.evervault.com/api#createRelay)

Creates a new [Relay](https://docs.evervault.com/relay).

### Request Body

- **destinationDomain**Required`string`

 The domain in front of which you would like to configure a Relay

- **routes**Required`object[]`

 A collection of route configurations for the Relay.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

- **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted. Defaults to true.

- **authentication**`string | null`

 The type of authentication required for the Relay

 Supported values

 `"api-key"`

 Requires API key

 `null`

 Allows unauthenticated requests

### Response Body

- **id**`string`

 The unique identifier for the Relay.

- **destinationDomain**`string`

 The domain in front of which the Relay should be configured.

- **evervaultDomain**`string`

 The Evervault managed domain to which requests to be relayed to the destination domain should be sent.

- **routes**`object[]`

 A collection of route configurations for the Relay.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

- **authentication**`string | null`

 The type of authentication required for the Relay

 Supported values

 `"api-key"`

 Requires API key

 `null`

 Allows unauthenticated requests

- **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted.

- **app**`string`

 The unique identifier for the app to which the Relay belongs.

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Relay was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Relay was updated.

## [List all Relays](https://docs.evervault.com/api#listRelays)

Lists all [Relays](https://docs.evervault.com/relay) for the App.

### Response Body

- **data**`object[]`

 An array of Relays belonging to the App.

 Show item properties

 - **id**`string`

 The unique identifier for the Relay.

 - **destinationDomain**`string`

 The domain in front of which the Relay should be configured.

 - **evervaultDomain**`string`

 The Evervault managed domain to which requests to be relayed to the destination domain should be sent.

 - **routes**`object[]`

 A collection of route configurations for the Relay.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **authentication**`string | null`

 The type of authentication required for the Relay

 Supported values

 `"api-key"`

 Requires API key

 `null`

 Allows unauthenticated requests

 - **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted.

 - **app**`string`

 The unique identifier for the app to which the Relay belongs.

 - **createdAt**`number`

 The exact time, in epoch milliseconds, when this Relay was created.

 - **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Relay was updated.

## [Retrieve a Relay](https://docs.evervault.com/api#fetchRelay)

Retrieves a [Relay](https://docs.evervault.com/relay) by its ID.

### Parameters

- **id**Required`string`

 The id of the Relay to be fetched.

### Response Body

- **id**`string`

 The unique identifier for the Relay.

- **destinationDomain**`string`

 The domain in front of which the Relay should be configured.

- **evervaultDomain**`string`

 The Evervault managed domain to which requests to be relayed to the destination domain should be sent.

- **routes**`object[]`

 A collection of route configurations for the Relay.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

- **authentication**`string | null`

 The type of authentication required for the Relay

 Supported values

 `"api-key"`

 Requires API key

 `null`

 Allows unauthenticated requests

- **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted.

- **app**`string`

 The unique identifier for the app to which the Relay belongs.

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Relay was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Relay was updated.

## [Updates a Relay](https://docs.evervault.com/api#updateRelay)

Updates a [Relay](https://docs.evervault.com/relay). Any properties not provided are left unchanged.

### Parameters

- **id**Required`string`

 The id of the Relay to be updated.

### Request Body

- **routes**`object[]`

 A collection of route configurations for the Relay. Any existing route configurations will be replaced with the new configurations.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

- **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted.

- **authentication**`string | null`

 The type of authentication required for the Relay.

 Supported values

 `"api-key"`

 `null`

### Response Body

- **id**`string`

 The unique identifier for the Relay.

- **destinationDomain**`string`

 The domain in front of which the Relay should be configured.

- **evervaultDomain**`string`

 The Evervault managed domain to which requests to be relayed to the destination domain should be sent.

- **routes**`object[]`

 A collection of route configurations for the Relay.

 Show item properties

 - **method**`string`

 The HTTP method that must be matched for the operation to be performed. For any method, use null.

 Supported values

 `"GET"`

 `"HEAD"`

 `"POST"`

 `"PUT"`

 `"DELETE"`

 `"PATCH"`

 - **path**Required`string`

 The path that must be matched for the operation to be performed. For wildcards, use '\*'. For a catchall of all subsequent paths, use '\*\*'.

 - **request**Required`object[]`

 The actions to be performed on the data on request.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

 - **response**Required`object[]`

 The actions to be performed on the data on response.

 Show item properties

 - **action**Required`string`

 The operation to perform on the selected data.

 Supported values

 `"encrypt"`

 `"decrypt"`

 - **selections**Required`object[]`

 The selections of data on which the operation will be performed.

 Show item properties

 - **type**`string`

 The type of the selector used to identify the data on which the action should be performed.

 Supported values

 `"header"`

 `selector` should be a case-insensitive header name

 `"json"`

 `selector` should be a valid JSONPath string to select fields in the JSON payload

 `"form"`

 `selector` should be an exact form field name

 - **role**`string`

 The role of the encrypted field that must be matched for the operation to be performed.

 - **selector**Required`string`

 The selector that identifies the data on which the action should be performed

- **authentication**`string | null`

 The type of authentication required for the Relay

 Supported values

 `"api-key"`

 Requires API key

 `null`

 Allows unauthenticated requests

- **encryptEmptyStrings**`boolean`

 Whether or not empty strings should be encrypted.

- **app**`string`

 The unique identifier for the app to which the Relay belongs.

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Relay was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Relay was updated.

## [Delete a Relay](https://docs.evervault.com/api#deleteRelay)

Deletes a [Relay](https://docs.evervault.com/relay). This action cannot be undone and the Relay domain will no longer forward requests to its destination domain.

### Parameters

- **id**Required`string`

 The id of the Relay to be deleted.

## [Create a Custom Domain](https://docs.evervault.com/api#createCustomDomain)

Creates a custom domain for the Relay

### Parameters

- **relay\_id**Required`string`

 The id of the Relay to which the custom domain should be added.

### Request Body

- **customDomain**Required`string`

 The customer managed domain to which requests to be relayed to your domain should be sent.

### Response Body

- **id**`string`

 The unique identifier for the custom domain.

- **customDomain**`string`

 The customer managed domain to which requests to be relayed to your domain should be sent.

- **relay**`string`

 The ID of the Relay with which this custom domain is associated.

- **status**`string`

 The status of the domains DNS verification.

 Supported values

 `"active"`

 The domain is active and can be used for requests

 `"inactive"`

 The domain is inactive and cannot be used for requests

- **validationRecord**`string`

 Validation TXT record to be added on the `_ev-custom-relay` subdomain of your custom domain

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was last updated.

## [List all Custom Domains](https://docs.evervault.com/api#fetchCustomDomainsForRelay)

Lists all custom domains for a [Relay](https://docs.evervault.com/relay).

### Parameters

- **relay\_id**Required`string`

 The id of the Relay whose custom domains should be fetched.

### Response Body

- **data**`object[]`

 Show item properties

 - **id**`string`

 The unique identifier for the custom domain.

 - **customDomain**`string`

 The customer managed domain to which requests to be relayed to your domain should be sent.

 - **relay**`string`

 The ID of the Relay with which this custom domain is associated.

 - **status**`string`

 The status of the domains DNS verification.

 Supported values

 `"active"`

 The domain is active and can be used for requests

 `"inactive"`

 The domain is inactive and cannot be used for requests

 - **validationRecord**`string`

 Validation TXT record to be added on the `_ev-custom-relay` subdomain of your custom domain

 - **createdAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was created.

 - **updatedAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was last updated.

## [Retrieve a Custom Domain](https://docs.evervault.com/api#retrieveCustomDomain)

Retrieves a custom domain for a [Relay](https://docs.evervault.com/relay).

### Parameters

- **relay\_id**Required`string`

 The id of the Relay to which the custom domain belongs.

- **id**Required`string`

 The id of the custom domain to be fetched.

### Response Body

- **id**`string`

 The unique identifier for the custom domain.

- **customDomain**`string`

 The customer managed domain to which requests to be relayed to your domain should be sent.

- **relay**`string`

 The ID of the Relay with which this custom domain is associated.

- **status**`string`

 The status of the domains DNS verification.

 Supported values

 `"active"`

 The domain is active and can be used for requests

 `"inactive"`

 The domain is inactive and cannot be used for requests

- **validationRecord**`string`

 Validation TXT record to be added on the `_ev-custom-relay` subdomain of your custom domain

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this custom domain was last updated.

## [Delete a Custom Domain](https://docs.evervault.com/api#deleteCustomDomain)

Deletes a custom domain for a [Relay](https://docs.evervault.com/relay). This action cannot be undone.

### Parameters

- **relay\_id**Required`string`

 The id of the Relay to which the custom domain belongs.

- **id**Required`string`

 The id of the custom domain to be deleted.

## [Insights](https://docs.evervault.com/api#insights)

The Evervault API provides several endpoints which can be used to retrieve additional information for cards and bin ranges. This can be used for tasks such as fraud detection and payment routing.

### Endpoints

- post/insights/cards

 [Card Insights](https://docs.evervault.com/api#createCardInsight)

- post/payments/bin-lookups

 [BIN Lookup](https://docs.evervault.com/api#createBinLookup)

- post/payments/par-lookups

 [PAR Lookup](https://docs.evervault.com/api#createParLookup)

## [Card Insights](https://docs.evervault.com/api#createCardInsight)

The Card Insights API allows you to perform address verification (AVS), name verification (ANI), CVV, email, and phone verification checks. You can also check the card's push and pull transaction capabilities and retrieve the Payment Account Reference (PAR).

Provide exactly one credential per request: either a `card` or a `networkToken`.

### Request Body

- **card**`object`

 The card details. Provide either `card` or `networkToken`, but not both.

 Show properties

 - **number**Required`string`

 The card number. This should be a valid Evervault encrypted card number or a valid plaintext card number.

 - **expiry**`object`

 The card expiry date. Required if the `address`, `cardholder`, or `cvv` extensions are requested.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

 - **cvv**`string`

 The card security code. This should be a valid Evervault encrypted CVV or a valid plaintext CVV. Required if the `cvv` extension is requested.

- **networkToken**`object`

 The network token details. Provide either `card` or `networkToken`, but not both. The `cvv` extension is not available for network tokens.

 Show properties

 - **number**Required`string`

 The network token number. This should be a valid Evervault encrypted token number or a valid plaintext token number.

 - **cryptogram**Required`string`

 The token cryptogram. This should be a valid Evervault encrypted cryptogram or a valid plaintext cryptogram.

 - **expiry**Required`object`

 The network token expiry date.

 Show properties

 - **month**Required`string`

 The network token expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The network token expiry year, in YY format (e.g. 29 for 2029)

 - **transactionIdentifier**`string`

 The transaction identifier for the token. Required for Amex and Discover network tokens.

 - **brand**`string`

 The card brand the token belongs to. Required for Amex and Discover network tokens.

 Supported values

 `"visa"`

 `"mastercard"`

 `"amex"`

 `"discover"`

 - **funding**`string`

 The funding type of the card the token belongs to. Required for Amex and Discover network tokens.

 Supported values

 `"credit"`

 `"debit"`

 `"prepaid"`

 - **eci**`string`

 The Electronic Commerce Indicator associated with the token.

- **extensions**`string[]`

 The extensions to the card insight request.

 Supported item values

 `"capabilities"`

 Check the card's push and pull transaction capabilities

 `"cvv"`

 Check the card's CVV verification

 `"cardholder"`

 Check the cardholder's name verification

 `"address"`

 Check the cardholder's address verification

 `"email"`

 Check the cardholder's email verification

 `"phone"`

 Check the cardholder's phone verification

 `"paymentAccountReference"`

 Retrieve the Payment Account Reference (PAR) for the card

- **cardholder**`object`

 Details about the cardholder that the name verification (ANI) is for. Required if the `cardholder` extension is requested.

 Show properties

 - **firstName**`string`

 The first name of the cardholder

 - **lastName**`string`

 The last name of the cardholder

 - **middleName**`string`

 The middle name of the cardholder

 - **suffix**`string`

 The name suffix of the cardholder

 - **ownerType**`string`

 Whether the cardholder is the primary or secondary account owner.

 Supported values

 `"primary"`

 Primary account owner

 `"secondary"`

 Secondary account owner

- **email**`string`

 The cardholder's email address that the email verification is for. Required if the `email` extension is requested.

- **phone**`string`

 The cardholder's phone number, in ISD format (`00` followed by the country calling code and the national number), that the phone verification is for. Required if the `phone` extension is requested.

- **address**`object`

 Details about the cardholder's address that the address verification (AVS) is for. Required if the `address` extension is requested.

 Show properties

 - **postalCode**Required`string`

 The ZIP or postal code.

 - **line1**`string`

 Street address line 1

 - **line2**`string`

 Street address line 2

 - **city**`string`

 The city name

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **country**`string`

 The country code.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

### Response Body

- **id**Required`string`

 The unique identifier for the Card Insight

- **fingerprint**Required`string`

 A unique, cryptographically secure identifier for the card number. Useful for deduplication.

- **bin**Required`object`

 The BIN details for the supplied card. This includes details such as the card brand, funding type, issuer, 3D Secure support and more.

 Show properties

 - **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

 - **funding**`string`

 The card funding type specifies the method by which transactions are financed.

 Supported values

 `"debit"`

 Draw funds directly from a linked bank account

 `"credit"`

 Provide a line of credit from which users can borrow funds for transactions

 `"prepaid"`

 Loaded with a set amount of funds in advance and can be used until the balance is depleted

 `"deferred-debit"`

 Combine aspects of debit and credit cards, allowing transactions to be debited from a linked account at a later date, usually monthly

 `"charge"`

 Require full payment of the balance at the end of each billing cycle, but do not have a pre-set spending limit

 - **segment**`string`

 The card segment indicates the primary market or usage category of the card.

 Supported values

 `"consumer"`

 Personal use cards

 `"commercial"`

 Cards used by large organizations or corporations

 `"business"`

 Small to medium-sized business use

 `"government"`

 Cards used by government entities

 `"payouts"`

 Cards designed to disburse payments like payroll or cashback

 `"all"`

 General-purpose cards not confined to a specific segment

 - **country**`string`

 The country associated with the card.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

 - **currency**`string`

 The currency associated with the card (ISO 4217)

 - **issuer**`string`

 The name of the issuer bank

 - **type**`string | null`

 Type of card or network token identified during the lookup.

 Supported values

 `"card"`

 `"network-token"`

 `null`

 - **productName**`string`

 The name of the product associated with the card

 - **fastFunds**`object`

 Specifies the availability of instant payment capabilities for card transactions, indicating whether funds can be transferred immediately both within the same country and across international borders.

 Show properties

 - **domestic**`boolean`

 When true, indicates that instant payments are supported for transactions within the same country/domestic market. This allows for immediate funds availability for local transfers.

 - **crossBorder**`boolean`

 When true, indicates that instant payments are supported for international transactions between different countries. This enables immediate funds availability for cross-border transfers.

 - **threeDS**`object`

 Metadata about 3DS capabilities, including supported versions and ACS (Access Control Server) indicators.

 Show properties

 - **supportedVersions**`object`

 The 3DS versions supported by the ACS and DS

 Show properties

 - **accessControlServer**`string[]`

 - **directoryServer**`string[]`

 - **acsInfoIndicators**`object[]`

 Array of ACS information indicators

 Show item properties

 - **code**`string`

 The indicator code, the following values are supported:

 - `authentication-available`
 - `attempts-supported`
 - `decoupled-authentication-supported`
 - `trustlist-supported`
 - `device-binding-supported`
 - `webauthn-authentication-supported`
 - `spc-authentication-supported`
 - `tra-exemption-supported`
 - `trustlist-exemption-supported`
 - `low-value-exemption-supported`
 - `secure-corporate-payments-exemption-supported`
 - `emvco-reserved`
 - `ds-reserved`

 **American Express only:**

 - `issuer-tra-exemption-supported`
 - `issuer-trustlist-exemption-supported`
 - `issuer-low-value-exemption-supported`
 - `issuer-secure-corporate-payments-exemption-supported`
 - `bridging-message-extension-supported`

 **Mastercard only:**

 - `smart-auth-direct-stand-in-only`
 - `smart-auth-direct`
 - `payment-transactions-supported`
 - `non-payment-transactions-supported`
 - `app-channel-supported`
 - `browser-channel-supported`
 - `app-acs-challenge-supported`
 - `browser-acs-challenge-supported`

 **Visa only:**

 - `issuer-tra-exemption-supported`
 - `data-only-supported`
 - `delegated-authentication-supported`
 - `digital-auth-framework-supported`

 - **indicator**`string`

 The raw numeric indicator value, ranges from 01 to 99

 - **description**`string`

 Human-readable description of the indicator

- **capabilities**`object`

 The push and pull capabilities of the card

 Show properties

 - **push**`object`

 Show properties

 - **enabled**`boolean`

 Indicates if push or pull transactions are enabled for the supplied card

 - **network**`string`

 The card network for the supplied card

 - **type**`string`

 The funding type of the card

 - **availability**`string`

 Indicates the typical time for payouts

 Supported values

 `"immediate"`

 `"next-day"`

 `"next-few"`

 - **regulated**`boolean`

 Indicates if the issuer is a regulated institution

 - **currency**`object`

 The currency of the card

 Show properties

 - **alphaCode**`string`

 The ISO 4217 alphabetic code for the currency

 - **numericCode**`string`

 The ISO 4217 numeric code for the currency

 - **country**`object`

 The country the card is issued in

 Show properties

 - **alphaCode**`string`

 The ISO 3166-1 two character alphabetic code for the country

 - **numericCode**`string`

 The ISO 3166-1 three digit code for the country

 - **pull**`object`

 Show properties

 - **enabled**`boolean`

 Indicates if push or pull transactions are enabled for the supplied card

 - **network**`string`

 The card network for the supplied card

 - **type**`string`

 The funding type of the card

 - **availability**`string`

 Indicates the typical time for payouts

 Supported values

 `"immediate"`

 `"next-day"`

 `"next-few"`

 - **regulated**`boolean`

 Indicates if the issuer is a regulated institution

 - **currency**`object`

 The currency of the card

 Show properties

 - **alphaCode**`string`

 The ISO 4217 alphabetic code for the currency

 - **numericCode**`string`

 The ISO 4217 numeric code for the currency

 - **country**`object`

 The country the card is issued in

 Show properties

 - **alphaCode**`string`

 The ISO 3166-1 two character alphabetic code for the country

 - **numericCode**`string`

 The ISO 3166-1 three digit code for the country

- **fees**`null`

 Deprecated. Always returns `null`. Previously the estimated network and interchange fees for push and pull transactions.

- **cardholder**`object`

 Show properties

 - **result**`object`

 The result

 Show properties

 - **value**`string`

 The raw result code returned for the ANI check

 Supported values

 `"M"`

 `"N"`

 `"U"`

 - **code**`string`

 A human readable version of the ANI result code

 Supported values

 `"match-performed"`

 `"no-match-performed"`

 `"unsupported"`

 - **fullName**`object`

 The result

 Show properties

 - **value**`string`

 The raw match code returned for the ANI check for the full name

 Supported values

 `"M"`

 `"P"`

 `"N"`

 `"U"`

 - **code**`string`

 A human readable version of the ANI match code

 Supported values

 `"match"`

 `"partial-match"`

 `"no-match"`

 `"unsupported"`

 - **firstName**`object`

 The result

 Show properties

 - **value**`string`

 The raw match code returned for the ANI check for the first name

 Supported values

 `"M"`

 `"P"`

 `"N"`

 `"U"`

 - **code**`string`

 A human readable version of the ANI match code

 Supported values

 `"match"`

 `"partial-match"`

 `"no-match"`

 `"unsupported"`

 - **lastName**`object`

 The result

 Show properties

 - **value**`string`

 The raw match code returned for the ANI check for the last name

 Supported values

 `"M"`

 `"P"`

 `"N"`

 `"U"`

 - **code**`string`

 A human readable version of the ANI match code

 Supported values

 `"match"`

 `"partial-match"`

 `"no-match"`

 `"unsupported"`

- **address**`object`

 Show properties

 - **avsIdentifier**`string`

 A unique identifier generated for this AVS verification

 - **networkIdentifier**`string`

 A network generated transaction identifier that is unique to every authorization and financial request.

 - **networkResponseCode**`object`

 Network response code returned when an authorization fails at the network or beyond

 Show properties

 - **value**`string`

 The raw network response code

 - **result**`object`

 The result of the address verification check (AVS)

 Show properties

 - **value**`string`

 The raw result code

 - **address**`string`

 The match code for the address portion of the AVS (excludes zip code)

 Supported values

 `"match"`

 `"no-match"`

 `"unknown"`

 `"unavailable"`

 - **zip**`string`

 The match code for the zip code portion of the address (excludes line1, line2, etc.)

 Supported values

 `"match"`

 `"no-match"`

 `"unknown"`

 `"unavailable"`

- **cvv**`object`

 The result of the CVV verification check

 Show properties

 - **value**`string`

 The raw match code returned from the CVV verification check

 - **code**`string`

 A human readable version of the CVV match code

- **email**`object`

 The result of the email verification check

 Show properties

 - **value**`string`

 The raw match code returned from the email verification check

 Supported values

 `"1"`

 `"2"`

 `"3"`

 `"U"`

 - **code**`string`

 A human readable version of the email match code

 Supported values

 `"match"`

 `"no-match"`

 `"not-performed"`

 `"unable-to-verify"`

- **phone**`object`

 The result of the phone verification check

 Show properties

 - **value**`string`

 The raw match code returned from the phone verification check

 Supported values

 `"1"`

 `"2"`

 `"3"`

 `"U"`

 - **code**`string`

 A human readable version of the phone match code

 Supported values

 `"match"`

 `"no-match"`

 `"not-performed"`

 `"unable-to-verify"`

- **paymentAccountReference**`string`

 The unique identifier of the Payment Account associated with this card.

- **createdAt**Required`number`

 Unix timestamp of when the card insight was created

## [BIN Lookup](https://docs.evervault.com/api#createBinLookup)

Performs a BIN lookup for the provided card number and retrieves associated information such as the card brand, country, issuer, and more.

### Request Body

- **number**Required`string`

 The card number for which the BIN lookup is being requested. It can be a plaintext Card number (FPAN) / Network Token number (DPAN), an encrypted Card number / Network Token number or simply just a BIN (6-10 first digits of a Card Number) for range lookup.

### Response Body

- **id**`string`

 The unique identifier for the BIN lookup

- **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

- **funding**`string`

 The card funding type specifies the method by which transactions are financed.

 Supported values

 `"debit"`

 Draw funds directly from a linked bank account

 `"credit"`

 Provide a line of credit from which users can borrow funds for transactions

 `"prepaid"`

 Loaded with a set amount of funds in advance and can be used until the balance is depleted

 `"deferred-debit"`

 Combine aspects of debit and credit cards, allowing transactions to be debited from a linked account at a later date, usually monthly

 `"charge"`

 Require full payment of the balance at the end of each billing cycle, but do not have a pre-set spending limit

- **segment**`string`

 The card segment indicates the primary market or usage category of the card.

 Supported values

 `"consumer"`

 Personal use cards

 `"commercial"`

 Cards used by large organizations or corporations

 `"business"`

 Small to medium-sized business use

 `"government"`

 Cards used by government entities

 `"payouts"`

 Cards designed to disburse payments like payroll or cashback

 `"all"`

 General-purpose cards not confined to a specific segment

- **country**`string`

 The country associated with the card.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

- **currency**`string`

 The currency associated with the card (ISO 4217)

- **issuer**`string`

 The name of the issuer bank

- **type**`string | null`

 Type of card range identified during the lookup

 Supported values

 `"card"`

 A card range was identified

 `"network-token"`

 A network token range was identified

 `null`

 None identified

- **productName**`string`

 The name of the product associated with the card

- **fastFunds**`object`

 Specifies the availability of instant payment capabilities for card transactions, indicating whether funds can be transferred immediately both within the same country and across international borders.

 Show properties

 - **domestic**`boolean`

 When true, indicates that instant payments are supported for transactions within the same country/domestic market. This allows for immediate funds availability for local transfers.

 - **crossBorder**`boolean`

 When true, indicates that instant payments are supported for international transactions between different countries. This enables immediate funds availability for cross-border transfers.

- **matchPrecision**`number`

 Indicates how many leading digits of the submitted BIN are confirmed by the matched data. A higher value means a more specific match. When multiple matches are found, the value represents the least precise BIN range the submitted BIN could belong to.

- **threeDS**`object`

 Metadata about 3DS capabilities, including supported versions and ACS (Access Control Server) indicators.

 Show properties

 - **supportedVersions**`object`

 The 3DS versions supported by the ACS and DS

 Show properties

 - **accessControlServer**`string[]`

 - **directoryServer**`string[]`

 - **acsInfoIndicators**`object[]`

 Array of ACS information indicators

 Show item properties

 - **code**`string`

 The indicator code, the following values are supported:

 - `authentication-available`
 - `attempts-supported`
 - `decoupled-authentication-supported`
 - `trustlist-supported`
 - `device-binding-supported`
 - `webauthn-authentication-supported`
 - `spc-authentication-supported`
 - `tra-exemption-supported`
 - `trustlist-exemption-supported`
 - `low-value-exemption-supported`
 - `secure-corporate-payments-exemption-supported`
 - `emvco-reserved`
 - `ds-reserved`

 **American Express only:**

 - `issuer-tra-exemption-supported`
 - `issuer-trustlist-exemption-supported`
 - `issuer-low-value-exemption-supported`
 - `issuer-secure-corporate-payments-exemption-supported`
 - `bridging-message-extension-supported`

 **Mastercard only:**

 - `smart-auth-direct-stand-in-only`
 - `smart-auth-direct`
 - `payment-transactions-supported`
 - `non-payment-transactions-supported`
 - `app-channel-supported`
 - `browser-channel-supported`
 - `app-acs-challenge-supported`
 - `browser-acs-challenge-supported`

 **Visa only:**

 - `issuer-tra-exemption-supported`
 - `data-only-supported`
 - `delegated-authentication-supported`
 - `digital-auth-framework-supported`

 - **indicator**`string`

 The raw numeric indicator value, ranges from 01 to 99

 - **description**`string`

 Human-readable description of the indicator

- **createdAt**`number`

 Unix timestamp of when the BIN lookup was created

## [PAR Lookup](https://docs.evervault.com/api#createParLookup)

Looks up the Payment Account Reference (PAR) for a card number or network token. A PAR is a stable identifier assigned by the card network that stays constant across card reissues, renewals, and replacements, and is shared by every network token derived from the card.

### Request Body

- **number**Required`string`

 The card number (FPAN) or network token number (DPAN) for which the PAR is being requested. It can be a plaintext or an Evervault-encrypted number, and must be 12-19 digits and pass a Luhn check.

### Response Body

- **id**`string`

 The unique identifier for the PAR lookup

- **paymentAccountReference**`string`

 The Payment Account Reference (PAR) for the supplied card. This is a stable identifier assigned by the card network that stays constant across card reissues, renewals, and replacements, and is shared by every network token derived from the card.

## [Merchants](https://docs.evervault.com/api#merchants)

### Endpoints

- post/payments/merchants

 [Create a Merchant](https://docs.evervault.com/api#createMerchant)

- get/payments/merchants

 [List Merchants](https://docs.evervault.com/api#listMerchants)

- get/payments/merchants/:merchant\_id

 [Retrieve a Merchant](https://docs.evervault.com/api#getMerchant)

- patch/payments/merchants/:merchant\_id

 [Update a Merchant](https://docs.evervault.com/api#updateMerchant)

- delete/payments/merchants/:merchant\_id

 [Delete a Merchant](https://docs.evervault.com/api#deleteMerchant)

## [Create a Merchant](https://docs.evervault.com/api#createMerchant)

Enrolls a Merchant with Card Networks.

In rare cases it can take up to 48 hours to enroll a merchant with each of the card networks. If you are still unable to provision network tokens after this period, please contact support@evervault.com

### Request Body

- **name**Required`string`

 The official name of the Merchant as recognized in transactions and communications. This name is used for display purposes and may be the company's trade name or a derived nickname.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme"`

- **shortName**`string`

 A shorter version of the Merchant's name. Optional. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

- **website**Required`string`

 The official website URL of the Merchant. The domain must use a valid IANA top-level domain. See https://data.iana.org/TLD/tlds-alpha-by-domain.txt

 Regex

 ``/^(?:https?://[a-z0-9.-]+\.[a-z]{2,63}|www\d{0,3}\.[a-z0-9.-]+\.[a-z]{2,63}|[a-z0-9.-]+\.[a-z]{2,63}/)(?:(?:[^\s()<>:]+|\((?:[^\s()<>:]+|\([^\s()<>:]+\))*\))*(?:\((?:[^\s()<>:]+|\([^\s()<>:]+\))*\)|[^\s`!()\[\]{};:'".,<>?Â«Â»â€œâ€â€˜â€™:]))?$/``

 Test

 Example

 `"https://www.acme.com"`

- **categoryCode**Required`string`

 The 4-digit Merchant Category Code (MCC).

- **business**Required`object`

 The business details of the Merchant.

 Show properties

 - **legalName**Required`string`

 The legal name under which the Merchant's business is registered.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme Corp"`

 - **address**Required`object`

 The physical address of the Merchant's principal place of business.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

- **networkTokens**`object`

 The Merchant's Network Tokens configuration. This field should only be populated if the Merchant has already been enrolled in one of the Card Network programs and can use an existing Token Requestor ID (TRID).

 Show properties

 - **enrolment**Required`object[]`

 Show item properties

 - **cardBrand**Required`string`

 The Card Brand for which the configuration belongs to.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 - **tokenRequestorIdentifier**Required`string`

 The existing Token Requestor ID assigned by the Card Brand.

- **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**Required`string[]`

 The domains the Merchant wants registered with Apple Pay. Only the domain name is required, without the protocol or path. For example, `example.com` is a valid domain, but `https://example.com` is not.

- **preChargebackAlerts**`object`

 The Merchant's pre-chargeback alert enrolment configuration. At least one of `ethocaAlert` or `verifiRdr` must be provided.

 Show properties

 - **merchantType**`string`

 The chargeback merchant type. When omitted, a default is applied.

 - **ethocaAlert**`object`

 The Merchant's Ethoca alert enrolment configuration.

 Show properties

 - **descriptors**Required`object[]`

 The billing descriptors to enroll for Ethoca alerts. Each `descriptor` must be 1–100 printable ASCII characters.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor to match against. Must contain printable ASCII characters only.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **verifiRdr**`object`

 The Merchant's Verifi RDR enrolment configuration. Provide either `bin` and `caid` together, or at least one ARN in `arns`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 Regex

 `/^[0-9]{6}$/`

 Test

 Example

 `"424242"`

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 Regex

 `/^[a-zA-Z0-9]{15}$/`

 Test

 Example

 `"123456789012345"`

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) to enroll.

### Response Body

- **id**Required`string`

 A unique identifier assigned to each Merchant.

- **name**Required`string`

 The official name of the Merchant as recognized in transactions and communications. This name is used for display purposes and may be the company's trade name or a derived nickname.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme"`

- **shortName**`string`

 A shorter version of the Merchant's name. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

- **website**Required`string`

 The official website URL of the Merchant. The domain must use a valid IANA top-level domain. See https://data.iana.org/TLD/tlds-alpha-by-domain.txt

- **business**`object`

 The business details of the Merchant.

 Show properties

 - **legalName**`string`

 The legal name under which the Merchant's business is registered.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme Corp"`

 - **address**`object`

 The physical address of the Merchant's principal place of business.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

- **categoryCode**`string`

 The 4-digit Merchant Category Code (MCC).

- **networkTokens**`object`

 The Merchant's Network Token configuration.

 Show properties

 - **enrolment**`object[]`

 An array detailing the Merchant's enrollment status for network token issuance across different card brands.

 Show item properties

 - **cardBrand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

 - **tokenRequestorIdentifier**`string | null`

 The unique Token Requestor Identifier (TRID) associated with the Merchant for the specific card brand. This identifier is used when creating Network Tokens for the Merchant.

 - **status**`string`

 The current stage of the Merchant's enrolment process for network token issuance with the specified card brand.

 Supported values

 `"active"`

 The Merchant is fully enrolled and can create Network Tokens for the card brand.

 `"inactive"`

 The Merchant is not enrolled for the card brand.

- **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**`object[]`

 The domains the Merchant has enrolled with Apple Pay and the status of the enrollment.

 Show item properties

 - **domain**`string`

 The top-level domain name of the Merchant's website.

 - **status**`string`

 The current status of the Merchant's Apple Pay enrollment for the specified domain. `active` means the Merchant is fully enrolled and can accept Apple Pay payments on the domain.

 Supported values

 `"active"`

 `"pending"`

 `"failed"`

- **preChargebackAlerts**`object`

 The Merchant's pre-chargeback alert enrolments, when configured.

 Show properties

 - **enrolments**Required`object[]`

 The merchant's enrolments with Ethoca and/or Verifi RDR.

 Show item properties

 - **type**Required`string`

 The enrolment network.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

 - **status**Required`string`

 The enrolment status. It can take 2–10 days to move from `PENDING` to `ACTIVE`.

 Supported values

 `"PENDING"`

 `"ACTIVE"`

 `"ACTION_REQUIRED"`

 `"CANCELLED"`

 - **ethocaAlert**`object`

 Ethoca alert enrolment details. Present when `type` is `ETHOCA_ALERT`.

 Show properties

 - **descriptors**`object[]`

 The billing descriptors enrolled for Ethoca alerts.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor matched against transactions.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **status**`string`

 The descriptor enrolment status.

 - **verifiRdr**`object`

 Verifi RDR enrolment details. Present when `type` is `VERIFI_RDR`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) enrolled.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Merchant was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Merchant was last updated.

## [List Merchants](https://docs.evervault.com/api#listMerchants)

Lists all Merchants that have been created.

### Parameters

- **page**`integer`

 The page number to retrieve.

- **pageSize**`integer`

 The number of Merchants to retrieve per page (default is 50).

- **q**`string`

 Filter the Merchants by name.

### Response Body

- **data**Required`object[]`

 Show item properties

 - **id**Required`string`

 A unique identifier assigned to each Merchant.

 - **name**Required`string`

 The official name of the Merchant as recognized in transactions and communications. This name is used for display purposes and may be the company's trade name or a derived nickname.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme"`

 - **shortName**`string`

 A shorter version of the Merchant's name. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

 - **website**Required`string`

 The official website URL of the Merchant. The domain must use a valid IANA top-level domain. See https://data.iana.org/TLD/tlds-alpha-by-domain.txt

 - **business**`object`

 The business details of the Merchant.

 Show properties

 - **legalName**`string`

 The legal name under which the Merchant's business is registered.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme Corp"`

 - **address**`object`

 The physical address of the Merchant's principal place of business.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

 - **categoryCode**`string`

 The 4-digit Merchant Category Code (MCC).

 - **networkTokens**`object`

 The Merchant's Network Token configuration.

 Show properties

 - **enrolment**`object[]`

 An array detailing the Merchant's enrollment status for network token issuance across different card brands.

 Show item properties

 - **cardBrand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

 - **tokenRequestorIdentifier**`string | null`

 The unique Token Requestor Identifier (TRID) associated with the Merchant for the specific card brand. This identifier is used when creating Network Tokens for the Merchant.

 - **status**`string`

 The current stage of the Merchant's enrolment process for network token issuance with the specified card brand.

 Supported values

 `"active"`

 The Merchant is fully enrolled and can create Network Tokens for the card brand.

 `"inactive"`

 The Merchant is not enrolled for the card brand.

 - **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**`object[]`

 The domains the Merchant has enrolled with Apple Pay and the status of the enrollment.

 Show item properties

 - **domain**`string`

 The top-level domain name of the Merchant's website.

 - **status**`string`

 The current status of the Merchant's Apple Pay enrollment for the specified domain. `active` means the Merchant is fully enrolled and can accept Apple Pay payments on the domain.

 Supported values

 `"active"`

 `"pending"`

 `"failed"`

 - **preChargebackAlerts**`object`

 The Merchant's pre-chargeback alert enrolments, when configured.

 Show properties

 - **enrolments**Required`object[]`

 The merchant's enrolments with Ethoca and/or Verifi RDR.

 Show item properties

 - **type**Required`string`

 The enrolment network.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

 - **status**Required`string`

 The enrolment status. It can take 2–10 days to move from `PENDING` to `ACTIVE`.

 Supported values

 `"PENDING"`

 `"ACTIVE"`

 `"ACTION_REQUIRED"`

 `"CANCELLED"`

 - **ethocaAlert**`object`

 Ethoca alert enrolment details. Present when `type` is `ETHOCA_ALERT`.

 Show properties

 - **descriptors**`object[]`

 The billing descriptors enrolled for Ethoca alerts.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor matched against transactions.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **status**`string`

 The descriptor enrolment status.

 - **verifiRdr**`object`

 Verifi RDR enrolment details. Present when `type` is `VERIFI_RDR`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) enrolled.

 - **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Merchant was created.

 - **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Merchant was last updated.

- **pageSize**Required`number`

 The number of Merchants retrieved per page.

- **nextPage**Required`number | null`

 The next page number to retrieve. If there are no additional Merchants, this will be `null`.

- **total**Required`number`

 The total count of all Merchants, after any filters.

## [Retrieve a Merchant](https://docs.evervault.com/api#getMerchant)

Retrieves a Merchant by its unique identifier.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

### Response Body

- **id**Required`string`

 A unique identifier assigned to each Merchant.

- **name**Required`string`

 The official name of the Merchant as recognized in transactions and communications. This name is used for display purposes and may be the company's trade name or a derived nickname.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme"`

- **shortName**`string`

 A shorter version of the Merchant's name. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

- **website**Required`string`

 The official website URL of the Merchant. The domain must use a valid IANA top-level domain. See https://data.iana.org/TLD/tlds-alpha-by-domain.txt

- **business**`object`

 The business details of the Merchant.

 Show properties

 - **legalName**`string`

 The legal name under which the Merchant's business is registered.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme Corp"`

 - **address**`object`

 The physical address of the Merchant's principal place of business.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

- **categoryCode**`string`

 The 4-digit Merchant Category Code (MCC).

- **networkTokens**`object`

 The Merchant's Network Token configuration.

 Show properties

 - **enrolment**`object[]`

 An array detailing the Merchant's enrollment status for network token issuance across different card brands.

 Show item properties

 - **cardBrand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

 - **tokenRequestorIdentifier**`string | null`

 The unique Token Requestor Identifier (TRID) associated with the Merchant for the specific card brand. This identifier is used when creating Network Tokens for the Merchant.

 - **status**`string`

 The current stage of the Merchant's enrolment process for network token issuance with the specified card brand.

 Supported values

 `"active"`

 The Merchant is fully enrolled and can create Network Tokens for the card brand.

 `"inactive"`

 The Merchant is not enrolled for the card brand.

- **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**`object[]`

 The domains the Merchant has enrolled with Apple Pay and the status of the enrollment.

 Show item properties

 - **domain**`string`

 The top-level domain name of the Merchant's website.

 - **status**`string`

 The current status of the Merchant's Apple Pay enrollment for the specified domain. `active` means the Merchant is fully enrolled and can accept Apple Pay payments on the domain.

 Supported values

 `"active"`

 `"pending"`

 `"failed"`

- **preChargebackAlerts**`object`

 The Merchant's pre-chargeback alert enrolments, when configured.

 Show properties

 - **enrolments**Required`object[]`

 The merchant's enrolments with Ethoca and/or Verifi RDR.

 Show item properties

 - **type**Required`string`

 The enrolment network.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

 - **status**Required`string`

 The enrolment status. It can take 2–10 days to move from `PENDING` to `ACTIVE`.

 Supported values

 `"PENDING"`

 `"ACTIVE"`

 `"ACTION_REQUIRED"`

 `"CANCELLED"`

 - **ethocaAlert**`object`

 Ethoca alert enrolment details. Present when `type` is `ETHOCA_ALERT`.

 Show properties

 - **descriptors**`object[]`

 The billing descriptors enrolled for Ethoca alerts.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor matched against transactions.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **status**`string`

 The descriptor enrolment status.

 - **verifiRdr**`object`

 Verifi RDR enrolment details. Present when `type` is `VERIFI_RDR`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) enrolled.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Merchant was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Merchant was last updated.

## [Update a Merchant](https://docs.evervault.com/api#updateMerchant)

Updates a Merchant by its unique identifier.

### Parameters

- **merchant\_id**Required`string`

 The id of the Merchant to be updated.

### Request Body

- **shortName**`string`

 A shorter version of the Merchant's name. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

- **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**`string[]`

 The domains the Merchant wants registered with Apple Pay. To remove a domain previously registered with Apple Pay, exclude it from the list. Only the domain name is required, without the protocol or path. For example, `example.com` is a valid domain, but `https://example.com` is not.

- **preChargebackAlerts**`object`

 Update or disable the Merchant's pre-chargeback alert enrolments. To enrol or re-enrol, provide at least one of `ethocaAlert` or `verifiRdr`. To disable, set `enabled` to `false`.

 Show properties

 - **merchantType**`string`

 The chargeback merchant type. When omitted, a default is applied.

 - **ethocaAlert**`object`

 The Merchant's Ethoca alert enrolment configuration.

 Show properties

 - **descriptors**Required`object[]`

 The billing descriptors to enroll for Ethoca alerts. Each `descriptor` must be 1–100 printable ASCII characters.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor to match against. Must contain printable ASCII characters only.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **verifiRdr**`object`

 The Merchant's Verifi RDR enrolment configuration. Provide either `bin` and `caid` together, or at least one ARN in `arns`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 Regex

 `/^[0-9]{6}$/`

 Test

 Example

 `"424242"`

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 Regex

 `/^[a-zA-Z0-9]{15}$/`

 Test

 Example

 `"123456789012345"`

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) to enroll.

 - **enabled**`boolean`

 Set to `false` to disable pre-chargeback alerts for the merchant and unenrol them. Omitting this field (or setting it to `true`) enrols or re-enrols the merchant.

### Response Body

- **id**Required`string`

 A unique identifier assigned to each Merchant.

- **name**Required`string`

 The official name of the Merchant as recognized in transactions and communications. This name is used for display purposes and may be the company's trade name or a derived nickname.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme"`

- **shortName**`string`

 A shorter version of the Merchant's name. When creating a 3D Secure session that references this Merchant by ID, `shortName` is used in place of `name` if `name` exceeds the 40-character limit imposed by the 3D Secure specification.

 Regex

 `/^[a-zA-Z0-9 ]{1,40}$/`

 Test

 Example

 `"Acme"`

- **website**Required`string`

 The official website URL of the Merchant. The domain must use a valid IANA top-level domain. See https://data.iana.org/TLD/tlds-alpha-by-domain.txt

- **business**`object`

 The business details of the Merchant.

 Show properties

 - **legalName**`string`

 The legal name under which the Merchant's business is registered.

 Regex

 `/^[a-zA-Z0-9 ]{1,60}$/`

 Test

 Example

 `"Acme Corp"`

 - **address**`object`

 The physical address of the Merchant's principal place of business.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

- **categoryCode**`string`

 The 4-digit Merchant Category Code (MCC).

- **networkTokens**`object`

 The Merchant's Network Token configuration.

 Show properties

 - **enrolment**`object[]`

 An array detailing the Merchant's enrollment status for network token issuance across different card brands.

 Show item properties

 - **cardBrand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

 - **tokenRequestorIdentifier**`string | null`

 The unique Token Requestor Identifier (TRID) associated with the Merchant for the specific card brand. This identifier is used when creating Network Tokens for the Merchant.

 - **status**`string`

 The current stage of the Merchant's enrolment process for network token issuance with the specified card brand.

 Supported values

 `"active"`

 The Merchant is fully enrolled and can create Network Tokens for the card brand.

 `"inactive"`

 The Merchant is not enrolled for the card brand.

- **applePay**`object`

 The Merchant's Apple Pay configuration.

 Show properties

 - **domains**`object[]`

 The domains the Merchant has enrolled with Apple Pay and the status of the enrollment.

 Show item properties

 - **domain**`string`

 The top-level domain name of the Merchant's website.

 - **status**`string`

 The current status of the Merchant's Apple Pay enrollment for the specified domain. `active` means the Merchant is fully enrolled and can accept Apple Pay payments on the domain.

 Supported values

 `"active"`

 `"pending"`

 `"failed"`

- **preChargebackAlerts**`object`

 The Merchant's pre-chargeback alert enrolments, when configured.

 Show properties

 - **enrolments**Required`object[]`

 The merchant's enrolments with Ethoca and/or Verifi RDR.

 Show item properties

 - **type**Required`string`

 The enrolment network.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

 - **status**Required`string`

 The enrolment status. It can take 2–10 days to move from `PENDING` to `ACTIVE`.

 Supported values

 `"PENDING"`

 `"ACTIVE"`

 `"ACTION_REQUIRED"`

 `"CANCELLED"`

 - **ethocaAlert**`object`

 Ethoca alert enrolment details. Present when `type` is `ETHOCA_ALERT`.

 Show properties

 - **descriptors**`object[]`

 The billing descriptors enrolled for Ethoca alerts.

 Show item properties

 - **descriptor**Required`string`

 The billing descriptor matched against transactions.

 - **matchType**Required`string`

 How the descriptor is matched against transactions.

 Supported values

 `"STARTS_WITH"`

 `"EXACT_MATCH"`

 - **status**`string`

 The descriptor enrolment status.

 - **verifiRdr**`object`

 Verifi RDR enrolment details. Present when `type` is `VERIFI_RDR`.

 Show properties

 - **bin**`string`

 The Bank Identification Number (BIN) associated with the Merchant. Must be exactly 6 digits.

 - **caid**`string`

 The Card Acceptor ID (CAID) associated with the Merchant. Must be exactly 15 alphanumeric characters.

 - **arns**`string[]`

 The Acquirer Reference Numbers (ARNs) enrolled.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Merchant was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Merchant was last updated.

## [Delete a Merchant](https://docs.evervault.com/api#deleteMerchant)

Deletes a Merchant by its unique identifier.

### Parameters

- **merchant\_id**Required`string`

 The id of the Merchant to be deleted.

## [Acquirers](https://docs.evervault.com/api#acquirers)

The Acquirer API allows you to enroll Acquirer details with Card Networks to enable use of other payment APIs such as [3D Secure](https://docs.evervault.com/api#3d-secure).

### Endpoints

- post/payments/acquirers

 [Create an Acquirer](https://docs.evervault.com/api#createAcquirer)

- get/payments/acquirers

 [List Acquirers](https://docs.evervault.com/api#listAcquirers)

- get/payments/acquirers/:acquirer\_id

 [Retrieve an Acquirer](https://docs.evervault.com/api#getAcquirer)

- patch/payments/acquirers/:acquirer\_id

 [Update an Acquirer](https://docs.evervault.com/api#updateAcquirer)

- delete/payments/acquirers/:acquirer\_id

 [Delete an Acquirer](https://docs.evervault.com/api#deleteAcquirer)

## [Create an Acquirer](https://docs.evervault.com/api#createAcquirer)

Creates an Acquirer to be used with 3DS sessions.

### Request Body

- **name**Required`string`

 The name of the Acquirer.

- **description**`string`

 The description of the Acquirer.

- **default**`boolean`

 Specifies whether this Acquirer is the default. Only one default Acquirer configuration can exist at a time; setting a new one clears the previous default. If none is defined, the first Acquirer created becomes the default. See the [Acquirers API](https://docs.evervault.com/api#acquirers) for details.

- **configurations**Required`object[]`

 The Acquirer configurations. Configurations are set according to each card network the Acquirer is associated with, and each `network` can only appear once. To use a different `bin`, `acquirerMerchantIdentifier`, or `country` for the same network, create a separate Acquirer.

 Show item properties

 - **network**Required`string`

 The card network of the Acquirer. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the Acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"424242"`

 - **acquirerMerchantIdentifier**Required`string`

 The merchant identifier associated with the configuration.

 - **country**Required`string`

 The country of the Acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

### Response Body

- **id**Required`string`

 The unique identifier of the acquirer configuration.

- **name**Required`string`

 The name of the acquirer configuration.

- **description**`string`

 The description of the acquirer configuration.

- **default**Required`boolean`

- **configurations**Required`object[]`

 The acquirer configuration settings.

 Show item properties

 - **network**Required`string`

 The card network of the Acquirer. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the Acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"424242"`

 - **acquirerMerchantIdentifier**Required`string`

 The merchant identifier the configuration is associated with.

 - **state**Required`string`

 - **country**Required`string`

 The country of the acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

## [List Acquirers](https://docs.evervault.com/api#listAcquirers)

Lists all Acquirers that have been created.

### Parameters

- **page**`integer`

 The page number to retrieve.

- **pageSize**`integer`

 The number of Acquirers to retrieve per page. The default is 50, which is also the maximum.

### Response Body

- **data**Required`object[]`

 Show item properties

 - **id**Required`string`

 The unique identifier of the acquirer configuration.

 - **name**Required`string`

 The name of the acquirer configuration.

 - **description**`string`

 The description of the acquirer configuration.

 - **default**Required`boolean`

 - **configurations**Required`object[]`

 The acquirer configuration settings.

 Show item properties

 - **network**Required`string`

 The card network of the Acquirer. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the Acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"424242"`

 - **acquirerMerchantIdentifier**Required`string`

 The merchant identifier the configuration is associated with.

 - **state**Required`string`

 - **country**Required`string`

 The country of the acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

- **pageSize**Required`number`

 The number of Acquirers retrieved per page.

- **nextPage**Required`number | null`

 The next page number to retrieve. If there are no additional Acquirers, this will be `null`.

- **total**Required`number`

 The total count of all Acquirers.

## [Retrieve an Acquirer](https://docs.evervault.com/api#getAcquirer)

Retrieves an Acquirer by its unique identifier.

### Parameters

- **acquirer\_id**Required`string`

 The unique identifier of the Acquirer.

### Response Body

- **id**Required`string`

 The unique identifier of the acquirer configuration.

- **name**Required`string`

 The name of the acquirer configuration.

- **description**`string`

 The description of the acquirer configuration.

- **default**Required`boolean`

- **configurations**Required`object[]`

 The acquirer configuration settings.

 Show item properties

 - **network**Required`string`

 The card network of the Acquirer. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the Acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"424242"`

 - **acquirerMerchantIdentifier**Required`string`

 The merchant identifier the configuration is associated with.

 - **state**Required`string`

 - **country**Required`string`

 The country of the acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

## [Update an Acquirer](https://docs.evervault.com/api#updateAcquirer)

Updates an Acquirer by its unique identifier.

### Parameters

- **acquirer\_id**Required`string`

 The id of the Acquirer to be updated.

### Request Body

- **name**`string`

 The name of the Acquirer.

- **description**`string`

 The description of the Acquirer.

- **default**`boolean`

 Specifies whether this Acquirer is the default. Only one default Acquirer configuration can exist at a time; setting a new one clears the previous default. See the [Acquirers API](https://docs.evervault.com/api#acquirers) for details.

- **configurations**`object[]`

 The Acquirer configurations. Configurations are set according to each card network the Acquirer is associated with, and each `network` can only appear once. To use a different `bin`, `acquirerMerchantIdentifier`, or `country` for the same network, create a separate Acquirer.

 Show item properties

 - **network**Required`string`

 The card network to use the configuration for. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**`string`

 The Bank Identification Number (BIN) of the acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 - **acquirerMerchantIdentifier**`string`

 The merchant identifier the configuration is associated with.

 - **country**`string`

 The country of the acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

### Response Body

- **id**Required`string`

 The unique identifier of the acquirer configuration.

- **name**Required`string`

 The name of the acquirer configuration.

- **description**`string`

 The description of the acquirer configuration.

- **default**Required`boolean`

- **configurations**Required`object[]`

 The acquirer configuration settings.

 Show item properties

 - **network**Required`string`

 The card network of the Acquirer. `discover` covers Discover, Diners Club, and JCB (US only).

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the Acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"424242"`

 - **acquirerMerchantIdentifier**Required`string`

 The merchant identifier the configuration is associated with.

 - **state**Required`string`

 - **country**Required`string`

 The country of the acquirer configuration, used when creating 3DS sessions.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

## [Delete an Acquirer](https://docs.evervault.com/api#deleteAcquirer)

Deletes an Acquirer by its unique identifier.

### Parameters

- **acquirer\_id**Required`string`

 The id of the Acquirer to be deleted.

## [Network Tokens](https://docs.evervault.com/api#network-tokens)

### Endpoints

- post/payments/network-tokens

 [Create a Network Token](https://docs.evervault.com/api#createNetworkToken)

- get/payments/network-tokens/:network\_token\_id

 [Retrieve a Network Token](https://docs.evervault.com/api#getNetworkToken)

- delete/payments/network-tokens/:network\_token\_id

 [Delete a Network Token](https://docs.evervault.com/api#deleteNetworkToken)

- post/payments/network-tokens/:network\_token\_id/cryptograms

 [Create a Cryptogram](https://docs.evervault.com/api#createNetworkTokenCryptogram)

- post/payments/network-tokens/:network\_token\_id/simulate

 [Simulate a Network Token Update](https://docs.evervault.com/api#simulateNetworkTokenUpdate)

- get/payments/network-tokens/:network\_token\_id/card-art

 [Retrieve Card Art](https://docs.evervault.com/api#getCardArt)

## [Create a Network Token](https://docs.evervault.com/api#createNetworkToken)

Create a Network Token for a given card.

### Request Body

- **card**Required

 The card to tokenize. Either an inline card object or the unique identifier of a Card created with the [Cards API](https://docs.evervault.com/api#card-account-updates).

 Show properties

 An inline card object.

 The unique identifier of a Card created with the [Cards API](https://docs.evervault.com/api#card-account-updates).

- **merchant**Required`string`

 The unique identifier of the Merchant previously created using the Evervault API. It denotes the Merchant to which the Network Token should be associated with.

### Response Body

- **id**Required`string`

 A unique identifier representing a specific Network Token.

- **number**Required`string`

 The unique number of the Network Token.

- **expiry**Required`object`

 The network token expiry date.

 Show properties

 - **month**Required`string`

 The network token expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The network token expiry year, in YY format (e.g. 29 for 2029)

- **card**Required`object`

 The details of the underlying encrypted card.

 Show properties

 - **lastFour**`string`

 The last four digits of the card number.

 - **expiry**`object`

 The expiry details of the card.

 Show properties

 - **month**`string`

 The month of the card's expiry date, in MM format (e.g. 12 for December)

 - **year**`string`

 The year of the card's expiry date, in YY format (e.g. 26 for 2026)

 - **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

- **tokenRequestorIdentifier**Required`string`

 The identifier of the Token Requestor (TRID) that requested the Network Token.

- **tokenServiceProvider**Required`string`

 The Token Service Provider (TSP) that issued the Network Token.

 Supported values

 `"mdes"`

 `"vts"`

 `"aets"`

- **paymentAccountReference**`string`

 The unique identifier of the Payment Account associated with this Network Token.

- **status**Required`string`

 The status of the Network Token. Active means the token is valid and can be used for payments. Inactive means the token exists but is not currently active. Blocked and provisioning are reserved for future use. Suspended means the token is temporarily unusable but may be reactivated by the issuer or transition to deleted. Deleted is a terminal state where the token is permanently removed and a new credential must be obtained. Expired means the token has passed its expiration date and should not be used for transactions.

 Supported values

 `"active"`

 `"inactive"`

 `"blocked"`

 `"provisioning"`

 `"suspended"`

 `"deleted"`

 `"expired"`

- **merchant**Required`string`

 The unique identifier of the Merchant associated with this Network Token.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Network Token was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Network Token was last updated.

## [Retrieve a Network Token](https://docs.evervault.com/api#getNetworkToken)

Retrieves a Network Token by its unique identifier.

### Parameters

- **network\_token\_id**Required`string`

 The unique identifier of the Network Token.

### Response Body

- **id**Required`string`

 A unique identifier representing a specific Network Token.

- **number**Required`string`

 The unique number of the Network Token.

- **expiry**Required`object`

 The network token expiry date.

 Show properties

 - **month**Required`string`

 The network token expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The network token expiry year, in YY format (e.g. 29 for 2029)

- **card**Required`object`

 The details of the underlying encrypted card.

 Show properties

 - **lastFour**`string`

 The last four digits of the card number.

 - **expiry**`object`

 The expiry details of the card.

 Show properties

 - **month**`string`

 The month of the card's expiry date, in MM format (e.g. 12 for December)

 - **year**`string`

 The year of the card's expiry date, in YY format (e.g. 26 for 2026)

 - **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

- **tokenRequestorIdentifier**Required`string`

 The identifier of the Token Requestor (TRID) that requested the Network Token.

- **tokenServiceProvider**Required`string`

 The Token Service Provider (TSP) that issued the Network Token.

 Supported values

 `"mdes"`

 `"vts"`

 `"aets"`

- **paymentAccountReference**`string`

 The unique identifier of the Payment Account associated with this Network Token.

- **status**Required`string`

 The status of the Network Token. Active means the token is valid and can be used for payments. Inactive means the token exists but is not currently active. Blocked and provisioning are reserved for future use. Suspended means the token is temporarily unusable but may be reactivated by the issuer or transition to deleted. Deleted is a terminal state where the token is permanently removed and a new credential must be obtained. Expired means the token has passed its expiration date and should not be used for transactions.

 Supported values

 `"active"`

 `"inactive"`

 `"blocked"`

 `"provisioning"`

 `"suspended"`

 `"deleted"`

 `"expired"`

- **merchant**Required`string`

 The unique identifier of the Merchant associated with this Network Token.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Network Token was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Network Token was last updated.

## [Delete a Network Token](https://docs.evervault.com/api#deleteNetworkToken)

Deletes a Network Token by its unique identifier.

### Parameters

- **network\_token\_id**Required`string`

 The unique identifier of the Network Token.

## [Create a Cryptogram](https://docs.evervault.com/api#createNetworkTokenCryptogram)

Creates a Network Token Cryptogram.

### Parameters

- **network\_token\_id**Required`string`

 The unique identifier of the Network Token.

### Response Body

- **id**Required`string`

 A unique identifier representing a specific Network Token Cryptogram.

- **cryptogram**Required`string`

 The value of the Network Token Cryptogram. This is the value that is used embedded in the Authorization request.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Network Token Cryptogram was created.

## [Simulate a Network Token Update](https://docs.evervault.com/api#simulateNetworkTokenUpdate)

Simulates an update to a Network Token so that you can test your integration. Sandbox only.

### Parameters

- **network\_token\_id**Required`string`

 The id of the Network Token

### Request Body

- **updateType**`string`

 The type of update to simulate.

 Supported values

 `"new-token-status"`

 `"new-card-expiry-and-last-four"`

 `"new-token-expiry-and-number"`

### Response Body

- **id**Required`string`

 A unique identifier representing a specific Network Token.

- **number**Required`string`

 The unique number of the Network Token.

- **expiry**Required`object`

 The network token expiry date.

 Show properties

 - **month**Required`string`

 The network token expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The network token expiry year, in YY format (e.g. 29 for 2029)

- **card**Required`object`

 The details of the underlying encrypted card.

 Show properties

 - **lastFour**`string`

 The last four digits of the card number.

 - **expiry**`object`

 The expiry details of the card.

 Show properties

 - **month**`string`

 The month of the card's expiry date, in MM format (e.g. 12 for December)

 - **year**`string`

 The year of the card's expiry date, in YY format (e.g. 26 for 2026)

 - **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

- **tokenRequestorIdentifier**Required`string`

 The identifier of the Token Requestor (TRID) that requested the Network Token.

- **tokenServiceProvider**Required`string`

 The Token Service Provider (TSP) that issued the Network Token.

 Supported values

 `"mdes"`

 `"vts"`

 `"aets"`

- **paymentAccountReference**`string`

 The unique identifier of the Payment Account associated with this Network Token.

- **status**Required`string`

 The status of the Network Token. Active means the token is valid and can be used for payments. Inactive means the token exists but is not currently active. Blocked and provisioning are reserved for future use. Suspended means the token is temporarily unusable but may be reactivated by the issuer or transition to deleted. Deleted is a terminal state where the token is permanently removed and a new credential must be obtained. Expired means the token has passed its expiration date and should not be used for transactions.

 Supported values

 `"active"`

 `"inactive"`

 `"blocked"`

 `"provisioning"`

 `"suspended"`

 `"deleted"`

 `"expired"`

- **merchant**Required`string`

 The unique identifier of the Merchant associated with this Network Token.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Network Token was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Network Token was last updated.

## [Retrieve Card Art](https://docs.evervault.com/api#getCardArt)

Retrieves the card art for a Network Token by its unique identifier.

### Parameters

- **network\_token\_id**Required`string`

 The unique identifier of the Network Token.

### Response Body

- **type**Required`string`

 The MIME type of the card art image.

- **data**Required`string`

 The base64-encoded image data of the card art.

- **width**Required`number`

 The width of the card art image in pixels.

- **height**Required`number`

 The height of the card art image in pixels.

## [3D Secure](https://docs.evervault.com/api#3d-secure)

3D Secure is a security protocol designed to prevent fraud in online card transactions. It adds an additional layer of authentication during the payment process.

### Endpoints

- post/payments/3ds-sessions

 [Create a 3DS Session](https://docs.evervault.com/api#createThreeDSSession)

- get/payments/3ds-sessions/:3ds\_session\_id

 [Retrieve a 3DS Session](https://docs.evervault.com/api#retrieveThreeDSSession)

## [Create a 3DS Session](https://docs.evervault.com/api#createThreeDSSession)

Creates a 3DS Session to initiate the 3DS Authentication process. The session ID must then be passed to our client-side SDK to complete the authentication process. [Learn more](https://docs.evervault.com/sdks/javascript#ui.threedsecure())

### Request Body

- **merchant**Required

 The merchant details. Either an inline merchant object or the unique identifier of a Merchant created with the [Merchants API](https://docs.evervault.com/api#merchants).

 Show properties

 An inline merchant object.

 The unique identifier of a Merchant created with the [Merchants API](https://docs.evervault.com/api#merchants).

- **card**Required

 The card details. Either an inline card object or the unique identifier of a Card created with the [Cards API](https://docs.evervault.com/api#card-account-updates).

 Show properties

 An inline card object.

 The unique identifier of a Card created with the [Cards API](https://docs.evervault.com/api#card-account-updates).

- **acquirer**

 The acquirer details to use for the 3DS session. Either an inline acquirer object or the unique identifier of an acquirer created with the [Acquirers API](https://docs.evervault.com/api#acquirers). If omitted, Evervault resolves the default acquirer configuration for the card's network.

 Show properties

 The acquirer of the payment.

 The unique identifier of an acquirer created with the [Acquirers API](https://docs.evervault.com/api#acquirers).

- **customer**`object`

 The details of the customer who initiated the transaction.

 Show properties

 - **name**`string`

 The name of the customer.

 Regex

 ``/^[a-zA-Z0-9 !"#$%&'()*+,-./:;<=>?@[\]^_`{|}~]{2,45}$/``

 Test

 Example

 `"Seamus Finnigan"`

 - **phone**`object[]`

 The phone number of the customer.

 Show item properties

 - **type**Required`string`

 The type of phone number.

 Supported values

 `"mobile"`

 `"home"`

 `"work"`

 - **countryCode**Required`string`

 The numerical country calling code of the phone number.

 - **number**Required`string`

 The phone number of the customer.

 - **email**`string`

 The email address of the customer.

 - **shipping**`object`

 The shipping details of the customer.

 Show properties

 - **address**`object`

 The shipping address.

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

 - **billing**`object`

 The billing details of the customer.

 Show properties

 - **address**`object`

 Show properties

 - **line1**Required`string`

 The first line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"123 Main St"`

 - **line2**`string`

 The second line of the address.

 Regex

 `/^[À-ÖØ-öø-ǿa-zA-Z0-9().\-_#,;/@$!% ]+$/`

 Test

 Example

 `"Floor 4"`

 - **city**Required`string`

 The city where the address is located.

 Regex

 `/^[0-9a-zA-Z _\-¡-￿]+$/`

 Test

 Example

 `"Springfield"`

 - **state**`string`

 The state or province code. Required when `country` is `us`, `ca`, or `au`.

 Format

 One- to three-letter subdivision code, usually for a state or province ([ISO 3166-2 subdivision](https://en.wikipedia.org/wiki/ISO_3166-2), lowercase)

 Example

 `"ny"`

 - **postalCode**Required`string`

 The postal code of the address.

 Regex

 `/^[0-9a-zA-Z ]*$/`

 Test

 Example

 `"13468"`

 - **country**Required`string`

 The country where the address is located.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"us"`

 - **taxIdentifier**`string`

 The tax identifier of the cardholder.

- **payment**`object`

 The payment details of the 3D Secure Authentication. This field is mandatory for transactions involving payment authentications but not required for non-payment authentications.

 Show properties

 One-Off Payment

 A payment that is made in a single transaction.

 Installment Payment

 A repeating payment for paying a total amount in multiple installments.

 Recurring Payment

 A repeating payment with a regular interval.

- **preferredVersions**`string[]`

 A prioritized list of preferred 3D Secure versions. If the first version is not supported, the next version in the list is attempted. If no preferred version is provided, the most optimal version is selected. If none of the specified versions are supported by the issuer, the session fails.

 Supported item values

 `"2.2.0"`

- **challenge**`object`

 Details about the 3DS challenge.

 Show properties

 - **preference**Required`string`

 The 3DS challenge preference.

 Supported values

 `"no-preference"`

 `"challenge-requested"`

 `"challenge-mandated"`

 `"no-challenge-requested"`

 - **reason**`string | null`

 The reason for not requesting a challenge. This value should only be present when the preference is `no-challenge-requested`.

 Supported values

 `"data-sharing"`

 `"low-value"`

 `"low-risk"`

 `"secure-corporate-payment"`

 `"authentication-already-performed"`

 `null`

- **initiator**`object`

 Details about the transaction initiation process.

 Show properties

 Customer-Initiated Transaction (CIT)

 Merchant-Initiated Transaction (MIT)

### Response Body

The 3D Secure API can be used in combination with our [Client-Side SDK's](https://docs.evervault.com/sdks/javascript#uithreedsecure) to authenticate cardholders using 3D Secure. This API allows you to create, retrieve and update 3D Secure sessions.

- **id**Required`string`

 A unique identifier assigned to each 3DS Authentication.

- **card**Required`object`

 Show properties

 - **lastFour**Required`string`

 The last four digits of the card number.

 - **expiry**Required`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

 - **brand**Required`string`

 The card brand.

 - **funding**Required`string`

 The card funding type.

 - **segment**Required`string`

 The card segment.

 - **issuer**`string`

 The name of the card issuer.

 - **country**Required`string`

 The country code of the card.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

 - **currency**Required`string`

 The currency code of the card. (ISO 4217 three-letter code)

- **acquirer**Required`object`

 The acquirer of the payment.

 Show properties

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"42424242"`

 - **merchantIdentifier**Required`string`

 The merchant identifier assigned by the acquirer.

 - **country**Required`string`

 The country code of the acquirer

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

- **merchant**Required`object`

 The merchant details.

 Show properties

 - **name**Required`string`

 The name of the merchant.

 - **website**Required`string`

 The website of the merchant.

 - **categoryCode**Required`string`

 The category code of the merchant.

 - **country**Required`string`

 The country code of the merchant.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

- **payment**`object`

 The payment details of the 3D Secure Authentication.

 Show properties

 Installment Payment

 A repeating payment for paying a total amount in multiple installments.

 One-Off Payment

 A payment that is made in a single transaction.

 Recurring Payment

 A repeating payment with a regular interval.

- **challenge**`object`

 Details about the 3DS challenge.

 Show properties

 - **preference**Required`string`

 The 3DS challenge preference.

 Supported values

 `"no-preference"`

 `"challenge-requested"`

 `"challenge-mandated"`

 `"no-challenge-requested"`

 - **reason**`string | null`

 The reason for not requesting a challenge. This value should only be present when the preference is `no-challenge-requested`.

 Supported values

 `"data-sharing"`

 `"low-value"`

 `"low-risk"`

 `"secure-corporate-payment"`

 `"authentication-already-performed"`

 `null`

- **initiator**`object`

 Details about the transaction initiation process.

 Show properties

 Customer-Initiated Transaction (CIT)

 Merchant-Initiated Transaction (MIT)

- **accessControlServer**`object`

 Details about the Access Control Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The Access Control Server's transaction identifier.

 - **referenceNumber**`string`

 The Access Control Server's reference number assigned by EMVCo.

 - **operatorIdentifier**`string | null`

 The identifier of the Access Control Server's operator, when the ACS provides it.

- **directoryServer**`object`

 Details about the Directory Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The Directory Server's transaction identifier.

 - **referenceNumber**`string`

 The Directory Server's reference number assigned by EMVCo.

 - **network**`string`

 The network of the Directory Server.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"jcb"`

 `"unionpay"`

 `"rupay"`

- **threeDSServer**`object`

 Details about the 3DS Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The unique identifier for the 3DS transaction.

- **version**Required`string`

 The 3D Secure version used to authenticate the session.

 Supported values

 `"2.2.0"`

- **status**Required`string`

 The status of the 3DS Authentication.

 Supported values

 `"action-required"`

 `"success"`

 `"failure"`

- **authentication**`object`

 The details of the 3DS Authentication. This field is present when the status is `success`.

 Show properties

 - **flow**Required`string`

 The authentication flow.

 Supported values

 `"frictionless"`

 `"challenge"`

 `"attempt"`

 - **methods**`string[]`

 The authentication method(s). This field is only present when the flow is `challenge`.

 Supported item values

 `"static-passcode"`

 `"sms-otp"`

 `"emv-card-reader-otp"`

 `"app-otp"`

 `"other-otp"`

 `"knowledge-based"`

 `"push-confirmation"`

 `"oob-biometrics"`

 `"oob-login"`

 `"oob-other"`

 `"webauthn"`

 `"secure-payment-confirmation"`

 `"behavioral-biometrics"`

 `"electronic"`

 `"decoupled"`

- **nextAction**`object`

 The next action required to complete the 3DS Authentication.

 Show properties

 - **type**Required`string`

 The next action required to progress the 3DS Authentication. If the type is `use-sdk` you must use our [Client-Side SDK](https://docs.evervault.com/sdks/javascript#ui.threedsecure()) to complete the 3DS Authentication.

 Supported values

 `"use-sdk"`

- **cryptogram**`string`

 The 3DS cryptogram (also called Authentication Value). This value must be retrieved and provided to the payment gateway when processing the payment. This value is only present when the status is `success` and is retained for one hour.

- **eci**`object`

 The details of the Electronic Commerce Indicator. This value is only present when the status is `success`.

 Show properties

 - **value**`string`

 The value of the ECI. Below are descriptions of each of the possible values:

 Mastercard:

 - `00`: Not authenticated. No liability shift.
 - `01`: Attempted (Stand-in) authentication. Liability shift applies.
 - `02`: Successful authentication. Liability shift applies.
 - `04`: Data only authentication. No liability shift.
 - `06`: Transaction is exempt from SCA. No liability shift.
 - `07`: Recurring transaction authenticated. Liability shift applies for initial transaction only.

 Visa, American Express, Discover, Diners Club, JCB:

 - `05`: Successful authentication. Liability shift applies.
 - `06`: Attempted (Stand-in) authentication. Liability shift applies.
 - `07`: Not authenticated. No liability shift.

 Supported values

 `"00"`

 `"01"`

 `"02"`

 `"04"`

 `"05"`

 `"06"`

 `"07"`

 - **descriptor**`string`

 The descriptor of the ECI. This value must be retrieved and provided to the payment gateway when processing the payment.

 Supported values

 `"fully-authenticated"`

 `"attempted"`

 `"not-authenticated"`

 - **liabilityShift**`boolean`

 A boolean value indicating whether the liability shift has occurred.

- **failureReason**`string`

 The reason for the 3DS Authentication failure. This field is present when the status is `failure` and can be used for troubleshooting.

 Supported values

 `"failed-authentication"`

 The authentication failed. Typically this is due to the cardholder failing to provide the correct 3DS authentication details. This transaction should be considered as potentially fraudulent.

 `"card-not-enrolled"`

 The card is not enrolled in 3DS and therefore cannot be authenticated.

 `"no-card-record"`

 The issuer has no record of the card. Verify the card details with the cardholder before retrying.

 `"suspected-fraud"`

 The transaction is suspected to be fraudulent. You should not process this transaction.

 `"invalid-acquirer-details"`

 The acquirer details are invalid. Please check the `acquirer` object for the correct details.

 `"cancelled"`

 The cardholder cancelled the transaction.

 `"unsupported-version"`

 The 3DS version is not supported.

 `"challenge-required"`

 This failure mode indicates that the cardholder is required to complete a challenge but the SDK has been mounted with the `failOnChallenge` option set to `true`.

 `"authentication-timed-out"`

 The authentication timed out. This is likely because the cardholder abandoned the transaction.

 `"acs-unavailable"`

 The Access Control Server associated with the card issuer was unavailable. Please try again later.

 `"directory-server-unavailable"`

 The Directory Server associated with the card network was unavailable. Please try again later.

 `"transient-system-failure"`

 A transient system failure occurred. This is likely due to a technical issue with the 3DS authentication process. Please try again later.

 `"invalid-card-details"`

 The card details are invalid. Please check the `card` object for the correct details and ensure the card is not expired.

 `"transaction-not-permitted"`

 The current session configuration is not permitted for this card. For example, defining a merchant intiated transaction reason of `secure-corporate-payment` for non-commercial cards.

 `"required-data-element-missing"`

 A required data element is missing. Please check the `card` object for the correct details and ensure all required data elements are present.

 `"protocol-error"`

 A protocol error occurred. This is likely due to a technical issue with the 3DS authentication process. Please try again later.

- **ares**`object`

 The details of the 3DS Authentication Response (ARes).

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 `"U"`

 `"A"`

 `"C"`

 `"D"`

 `"R"`

 `"I"`

 - **detail**`string`

 The detailed description of the transaction status.

 - **transStatusReason**`object | null`

 The reason for the transaction status if transStatus is 'N', 'U' or 'R'.

 Show properties

 - **value**`string`

 The raw value of the transaction status reason.

 - **detail**`string`

 The detailed description of the transaction status reason.

 - **cardholderInfo**`string | null`

 A message from the card issuer to display to the cardholder, such as guidance to contact their bank. Maximum 128 characters.

- **cres**`object | null`

 The details of the 3DS Challenge Response (CRes).

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 - **detail**`string`

 The detailed description of the transaction status.

- **rreq**`object | null`

 The result of the 3DS authentication when a challenge has occurred.

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 `"U"`

 `"A"`

 `"R"`

 - **detail**`string`

 The detailed description of the transaction status. Below are descriptions of each of the possible values:

 - `Y` - Authentication Verification Successful.
 - `N` - Not Authenticated/Account Not Verified; Transaction denied.
 - `U` - Authentication/Account Verification Could Not Be Performed; Technical or other problem.
 - `A` - Attempts Processing Performed; Not Authenticated/Verified, but a proof of attempted authentication/verification is provided.
 - `R` - Authentication/Account Verification Rejected; Issuer is rejecting.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this 3DS-Session was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this 3DS-Session was last updated.

## [Retrieve a 3DS Session](https://docs.evervault.com/api#retrieveThreeDSSession)

Retrieve a 3DS Session.

### Parameters

- **3ds\_session\_id**Required`string`

 The id of the session

### Response Body

The 3D Secure API can be used in combination with our [Client-Side SDK's](https://docs.evervault.com/sdks/javascript#uithreedsecure) to authenticate cardholders using 3D Secure. This API allows you to create, retrieve and update 3D Secure sessions.

- **id**Required`string`

 A unique identifier assigned to each 3DS Authentication.

- **card**Required`object`

 Show properties

 - **lastFour**Required`string`

 The last four digits of the card number.

 - **expiry**Required`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

 - **brand**Required`string`

 The card brand.

 - **funding**Required`string`

 The card funding type.

 - **segment**Required`string`

 The card segment.

 - **issuer**`string`

 The name of the card issuer.

 - **country**Required`string`

 The country code of the card.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

 - **currency**Required`string`

 The currency code of the card. (ISO 4217 three-letter code)

- **acquirer**Required`object`

 The acquirer of the payment.

 Show properties

 - **bin**Required`string`

 The Bank Identification Number (BIN) of the acquirer. Must be 6 to 11 digits.

 Regex

 `/^[0-9]{6,11}$/`

 Test

 Example

 `"42424242"`

 - **merchantIdentifier**Required`string`

 The merchant identifier assigned by the acquirer.

 - **country**Required`string`

 The country code of the acquirer

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

- **merchant**Required`object`

 The merchant details.

 Show properties

 - **name**Required`string`

 The name of the merchant.

 - **website**Required`string`

 The website of the merchant.

 - **categoryCode**Required`string`

 The category code of the merchant.

 - **country**Required`string`

 The country code of the merchant.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"ie"`

- **payment**`object`

 The payment details of the 3D Secure Authentication.

 Show properties

 Installment Payment

 A repeating payment for paying a total amount in multiple installments.

 One-Off Payment

 A payment that is made in a single transaction.

 Recurring Payment

 A repeating payment with a regular interval.

- **challenge**`object`

 Details about the 3DS challenge.

 Show properties

 - **preference**Required`string`

 The 3DS challenge preference.

 Supported values

 `"no-preference"`

 `"challenge-requested"`

 `"challenge-mandated"`

 `"no-challenge-requested"`

 - **reason**`string | null`

 The reason for not requesting a challenge. This value should only be present when the preference is `no-challenge-requested`.

 Supported values

 `"data-sharing"`

 `"low-value"`

 `"low-risk"`

 `"secure-corporate-payment"`

 `"authentication-already-performed"`

 `null`

- **initiator**`object`

 Details about the transaction initiation process.

 Show properties

 Customer-Initiated Transaction (CIT)

 Merchant-Initiated Transaction (MIT)

- **accessControlServer**`object`

 Details about the Access Control Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The Access Control Server's transaction identifier.

 - **referenceNumber**`string`

 The Access Control Server's reference number assigned by EMVCo.

 - **operatorIdentifier**`string | null`

 The identifier of the Access Control Server's operator, when the ACS provides it.

- **directoryServer**`object`

 Details about the Directory Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The Directory Server's transaction identifier.

 - **referenceNumber**`string`

 The Directory Server's reference number assigned by EMVCo.

 - **network**`string`

 The network of the Directory Server.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"jcb"`

 `"unionpay"`

 `"rupay"`

- **threeDSServer**`object`

 Details about the 3DS Server involved in the 3DS transaction.

 Show properties

 - **transactionIdentifier**`string`

 The unique identifier for the 3DS transaction.

- **version**Required`string`

 The 3D Secure version used to authenticate the session.

 Supported values

 `"2.2.0"`

- **status**Required`string`

 The status of the 3DS Authentication.

 Supported values

 `"action-required"`

 `"success"`

 `"failure"`

- **authentication**`object`

 The details of the 3DS Authentication. This field is present when the status is `success`.

 Show properties

 - **flow**Required`string`

 The authentication flow.

 Supported values

 `"frictionless"`

 `"challenge"`

 `"attempt"`

 - **methods**`string[]`

 The authentication method(s). This field is only present when the flow is `challenge`.

 Supported item values

 `"static-passcode"`

 `"sms-otp"`

 `"emv-card-reader-otp"`

 `"app-otp"`

 `"other-otp"`

 `"knowledge-based"`

 `"push-confirmation"`

 `"oob-biometrics"`

 `"oob-login"`

 `"oob-other"`

 `"webauthn"`

 `"secure-payment-confirmation"`

 `"behavioral-biometrics"`

 `"electronic"`

 `"decoupled"`

- **nextAction**`object`

 The next action required to complete the 3DS Authentication.

 Show properties

 - **type**Required`string`

 The next action required to progress the 3DS Authentication. If the type is `use-sdk` you must use our [Client-Side SDK](https://docs.evervault.com/sdks/javascript#ui.threedsecure()) to complete the 3DS Authentication.

 Supported values

 `"use-sdk"`

- **cryptogram**`string`

 The 3DS cryptogram (also called Authentication Value). This value must be retrieved and provided to the payment gateway when processing the payment. This value is only present when the status is `success` and is retained for one hour.

- **eci**`object`

 The details of the Electronic Commerce Indicator. This value is only present when the status is `success`.

 Show properties

 - **value**`string`

 The value of the ECI. Below are descriptions of each of the possible values:

 Mastercard:

 - `00`: Not authenticated. No liability shift.
 - `01`: Attempted (Stand-in) authentication. Liability shift applies.
 - `02`: Successful authentication. Liability shift applies.
 - `04`: Data only authentication. No liability shift.
 - `06`: Transaction is exempt from SCA. No liability shift.
 - `07`: Recurring transaction authenticated. Liability shift applies for initial transaction only.

 Visa, American Express, Discover, Diners Club, JCB:

 - `05`: Successful authentication. Liability shift applies.
 - `06`: Attempted (Stand-in) authentication. Liability shift applies.
 - `07`: Not authenticated. No liability shift.

 Supported values

 `"00"`

 `"01"`

 `"02"`

 `"04"`

 `"05"`

 `"06"`

 `"07"`

 - **descriptor**`string`

 The descriptor of the ECI. This value must be retrieved and provided to the payment gateway when processing the payment.

 Supported values

 `"fully-authenticated"`

 `"attempted"`

 `"not-authenticated"`

 - **liabilityShift**`boolean`

 A boolean value indicating whether the liability shift has occurred.

- **failureReason**`string`

 The reason for the 3DS Authentication failure. This field is present when the status is `failure` and can be used for troubleshooting.

 Supported values

 `"failed-authentication"`

 The authentication failed. Typically this is due to the cardholder failing to provide the correct 3DS authentication details. This transaction should be considered as potentially fraudulent.

 `"card-not-enrolled"`

 The card is not enrolled in 3DS and therefore cannot be authenticated.

 `"no-card-record"`

 The issuer has no record of the card. Verify the card details with the cardholder before retrying.

 `"suspected-fraud"`

 The transaction is suspected to be fraudulent. You should not process this transaction.

 `"invalid-acquirer-details"`

 The acquirer details are invalid. Please check the `acquirer` object for the correct details.

 `"cancelled"`

 The cardholder cancelled the transaction.

 `"unsupported-version"`

 The 3DS version is not supported.

 `"challenge-required"`

 This failure mode indicates that the cardholder is required to complete a challenge but the SDK has been mounted with the `failOnChallenge` option set to `true`.

 `"authentication-timed-out"`

 The authentication timed out. This is likely because the cardholder abandoned the transaction.

 `"acs-unavailable"`

 The Access Control Server associated with the card issuer was unavailable. Please try again later.

 `"directory-server-unavailable"`

 The Directory Server associated with the card network was unavailable. Please try again later.

 `"transient-system-failure"`

 A transient system failure occurred. This is likely due to a technical issue with the 3DS authentication process. Please try again later.

 `"invalid-card-details"`

 The card details are invalid. Please check the `card` object for the correct details and ensure the card is not expired.

 `"transaction-not-permitted"`

 The current session configuration is not permitted for this card. For example, defining a merchant intiated transaction reason of `secure-corporate-payment` for non-commercial cards.

 `"required-data-element-missing"`

 A required data element is missing. Please check the `card` object for the correct details and ensure all required data elements are present.

 `"protocol-error"`

 A protocol error occurred. This is likely due to a technical issue with the 3DS authentication process. Please try again later.

- **ares**`object`

 The details of the 3DS Authentication Response (ARes).

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 `"U"`

 `"A"`

 `"C"`

 `"D"`

 `"R"`

 `"I"`

 - **detail**`string`

 The detailed description of the transaction status.

 - **transStatusReason**`object | null`

 The reason for the transaction status if transStatus is 'N', 'U' or 'R'.

 Show properties

 - **value**`string`

 The raw value of the transaction status reason.

 - **detail**`string`

 The detailed description of the transaction status reason.

 - **cardholderInfo**`string | null`

 A message from the card issuer to display to the cardholder, such as guidance to contact their bank. Maximum 128 characters.

- **cres**`object | null`

 The details of the 3DS Challenge Response (CRes).

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 - **detail**`string`

 The detailed description of the transaction status.

- **rreq**`object | null`

 The result of the 3DS authentication when a challenge has occurred.

 Show properties

 - **transStatus**`object`

 The transaction status.

 Show properties

 - **value**`string`

 The raw value of the transaction status.

 Supported values

 `"Y"`

 `"N"`

 `"U"`

 `"A"`

 `"R"`

 - **detail**`string`

 The detailed description of the transaction status. Below are descriptions of each of the possible values:

 - `Y` - Authentication Verification Successful.
 - `N` - Not Authenticated/Account Not Verified; Transaction denied.
 - `U` - Authentication/Account Verification Could Not Be Performed; Technical or other problem.
 - `A` - Attempts Processing Performed; Not Authenticated/Verified, but a proof of attempted authentication/verification is provided.
 - `R` - Authentication/Account Verification Rejected; Issuer is rejecting.

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this 3DS-Session was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this 3DS-Session was last updated.

## [Card Account Updates](https://docs.evervault.com/api#card-account-updates)

If your account has access to [Card Account Updater](https://docs.evervault.com/cards/card-account-updater) you can use the Card Account Updater API to register cards for automatic updates. If an update is available for a card, the `replacement` field will be populated with the identifier of the new card.

### Endpoints

- post/payments/cards

 [Register a Card](https://docs.evervault.com/api#registerCard)

- get/payments/cards/:card\_id

 [Retrieve a Card](https://docs.evervault.com/api#getCard)

- delete/payments/cards/:card\_id

 [Delete a Card](https://docs.evervault.com/api#deleteCard)

- post/payments/cards/:card\_id/simulate

 [Simulate a Card Update](https://docs.evervault.com/api#simulateCardUpdate)

## [Register a Card](https://docs.evervault.com/api#registerCard)

When registering a card, you can provide either an Evervault encrypted card number or a plaintext card number. If you provide a plaintext card number it will be encrypted and the encrypted value will be returned in the response.

Card registration is idempotent on card number. Registering the same card number a second time returns the existing Card object, rather than creating a new one. This means you can use the Card object `id` as a unique identifier. If you register an existing card number but with a different expiry date, the existing Card object is updated with the new date, and Evervault returns a `200 OK` response. A `201 Created` response indicates that a new Card object was created.

### Request Body

- **number**Required`string`

 The card number. This should be a valid Evervault encrypted card number or a valid plaintext card number.

- **expiry**Required`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

### Response Body

- **id**`string`

 The unique identifier for the card.

- **number**Required`string`

 The Evervault encrypted card number. This can be decrypted using Relay decryption or using a function.

- **expiry**`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

- **bin**Required`string`

 The first 6 or 8 digits of the card number.

- **lastFour**Required`string`

 The last 4 digits of the card number.

- **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

- **funding**`string`

 The card funding type specifies the method by which transactions are financed.

 Supported values

 `"debit"`

 Draw funds directly from a linked bank account

 `"credit"`

 Provide a line of credit from which users can borrow funds for transactions

 `"prepaid"`

 Loaded with a set amount of funds in advance and can be used until the balance is depleted

 `"deferred-debit"`

 Combine aspects of debit and credit cards, allowing transactions to be debited from a linked account at a later date, usually monthly

 `"charge"`

 Require full payment of the balance at the end of each billing cycle, but do not have a pre-set spending limit

- **segment**`string`

 The card segment indicates the primary market or usage category of the card.

 Supported values

 `"consumer"`

 Personal use cards

 `"commercial"`

 Cards used by large organizations or corporations

 `"business"`

 Small to medium-sized business use

 `"government"`

 Cards used by government entities

 `"payouts"`

 Cards designed to disburse payments like payroll or cashback

 `"all"`

 General-purpose cards not confined to a specific segment

- **country**`string`

 The country where the card was issued.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

- **currency**`string`

 The currency of the card.

 Format

 Three-letter alphabetic code for the currency ([ISO 4217](https://en.wikipedia.org/wiki/ISO_4217#Active_codes_(list_one)), lowercase)

 Example

 `"gbp"`

- **issuer**`string`

 The name of the card issuer.

- **status**`string`

 The current status of the card.

 Supported values

 `"active"`

 The card is active and can be used for transactions.

 `"replaced"`

 The card has been replaced by another card (e.g. expired, lost or stolen).

 `"closed"`

 The card account has been closed and can no longer be used for transactions.

 `"invalid"`

 The card is invalid and cannot be used for transactions or updated.

- **replacement**`string | null`

 The ID of the replacement card. This field is only present if the card has been replaced.

- **automaticUpdates**`string`

 The status of Card Account Updater on this card. Evervault currently supports Card Account Updates for Visa, Mastercard and American Express cards.

 Supported values

 `"enabled"`

 `"issuer-not-enrolled"`

 `"disabled"`

- **createdAt**Required`number`

 The Unix timestamp of when the card was created.

- **updatedAt**`number | null`

 The Unix timestamp of when the card was last updated.

## [Retrieve a Card](https://docs.evervault.com/api#getCard)

Retrieves a Card by its unique identifier.

### Parameters

- **card\_id**Required`string`

 The unique identifier of the Card.

### Response Body

- **id**`string`

 The unique identifier for the card.

- **number**Required`string`

 The Evervault encrypted card number. This can be decrypted using Relay decryption or using a function.

- **expiry**`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

- **bin**Required`string`

 The first 6 or 8 digits of the card number.

- **lastFour**Required`string`

 The last 4 digits of the card number.

- **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

- **funding**`string`

 The card funding type specifies the method by which transactions are financed.

 Supported values

 `"debit"`

 Draw funds directly from a linked bank account

 `"credit"`

 Provide a line of credit from which users can borrow funds for transactions

 `"prepaid"`

 Loaded with a set amount of funds in advance and can be used until the balance is depleted

 `"deferred-debit"`

 Combine aspects of debit and credit cards, allowing transactions to be debited from a linked account at a later date, usually monthly

 `"charge"`

 Require full payment of the balance at the end of each billing cycle, but do not have a pre-set spending limit

- **segment**`string`

 The card segment indicates the primary market or usage category of the card.

 Supported values

 `"consumer"`

 Personal use cards

 `"commercial"`

 Cards used by large organizations or corporations

 `"business"`

 Small to medium-sized business use

 `"government"`

 Cards used by government entities

 `"payouts"`

 Cards designed to disburse payments like payroll or cashback

 `"all"`

 General-purpose cards not confined to a specific segment

- **country**`string`

 The country where the card was issued.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

- **currency**`string`

 The currency of the card.

 Format

 Three-letter alphabetic code for the currency ([ISO 4217](https://en.wikipedia.org/wiki/ISO_4217#Active_codes_(list_one)), lowercase)

 Example

 `"gbp"`

- **issuer**`string`

 The name of the card issuer.

- **status**`string`

 The current status of the card.

 Supported values

 `"active"`

 The card is active and can be used for transactions.

 `"replaced"`

 The card has been replaced by another card (e.g. expired, lost or stolen).

 `"closed"`

 The card account has been closed and can no longer be used for transactions.

 `"invalid"`

 The card is invalid and cannot be used for transactions or updated.

- **replacement**`string | null`

 The ID of the replacement card. This field is only present if the card has been replaced.

- **automaticUpdates**`string`

 The status of Card Account Updater on this card. Evervault currently supports Card Account Updates for Visa, Mastercard and American Express cards.

 Supported values

 `"enabled"`

 `"issuer-not-enrolled"`

 `"disabled"`

- **createdAt**Required`number`

 The Unix timestamp of when the card was created.

- **updatedAt**`number | null`

 The Unix timestamp of when the card was last updated.

## [Delete a Card](https://docs.evervault.com/api#deleteCard)

Deletes a Card by its unique identifier.

### Parameters

- **card\_id**Required`string`

 The unique identifier of the Card.

## [Simulate a Card Update](https://docs.evervault.com/api#simulateCardUpdate)

Simulates an update to a Card so that you can test your Card Account Updater integration. This endpoint is only available for [Sandbox Apps](https://docs.evervault.com/developers/sandbox).

### Parameters

- **card\_id**Required`string`

 The id of the Card

### Request Body

The request body for simulating a card update differs depending on the type of event you want to simulate.

Type

`object`

### Response Body

- **id**`string`

 The unique identifier for the card.

- **number**Required`string`

 The Evervault encrypted card number. This can be decrypted using Relay decryption or using a function.

- **expiry**`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

- **bin**Required`string`

 The first 6 or 8 digits of the card number.

- **lastFour**Required`string`

 The last 4 digits of the card number.

- **brand**`string`

 The card brand associated with the payment card.

 Supported values

 `"visa"`

 `"mastercard"`

 `"american-express"`

 `"discover"`

 `"diners-club"`

 `"jcb"`

 `"unionpay"`

- **funding**`string`

 The card funding type specifies the method by which transactions are financed.

 Supported values

 `"debit"`

 Draw funds directly from a linked bank account

 `"credit"`

 Provide a line of credit from which users can borrow funds for transactions

 `"prepaid"`

 Loaded with a set amount of funds in advance and can be used until the balance is depleted

 `"deferred-debit"`

 Combine aspects of debit and credit cards, allowing transactions to be debited from a linked account at a later date, usually monthly

 `"charge"`

 Require full payment of the balance at the end of each billing cycle, but do not have a pre-set spending limit

- **segment**`string`

 The card segment indicates the primary market or usage category of the card.

 Supported values

 `"consumer"`

 Personal use cards

 `"commercial"`

 Cards used by large organizations or corporations

 `"business"`

 Small to medium-sized business use

 `"government"`

 Cards used by government entities

 `"payouts"`

 Cards designed to disburse payments like payroll or cashback

 `"all"`

 General-purpose cards not confined to a specific segment

- **country**`string`

 The country where the card was issued.

 Format

 Two-letter country code ([ISO 3166-1 Alpha-2](https://en.wikipedia.org/wiki/ISO_3166-1_alpha-2), lowercase)

 Example

 `"gb"`

- **currency**`string`

 The currency of the card.

 Format

 Three-letter alphabetic code for the currency ([ISO 4217](https://en.wikipedia.org/wiki/ISO_4217#Active_codes_(list_one)), lowercase)

 Example

 `"gbp"`

- **issuer**`string`

 The name of the card issuer.

- **status**`string`

 The current status of the card.

 Supported values

 `"active"`

 The card is active and can be used for transactions.

 `"replaced"`

 The card has been replaced by another card (e.g. expired, lost or stolen).

 `"closed"`

 The card account has been closed and can no longer be used for transactions.

 `"invalid"`

 The card is invalid and cannot be used for transactions or updated.

- **replacement**`string | null`

 The ID of the replacement card. This field is only present if the card has been replaced.

- **automaticUpdates**`string`

 The status of Card Account Updater on this card. Evervault currently supports Card Account Updates for Visa, Mastercard and American Express cards.

 Supported values

 `"enabled"`

 `"issuer-not-enrolled"`

 `"disabled"`

- **createdAt**Required`number`

 The Unix timestamp of when the card was created.

- **updatedAt**`number | null`

 The Unix timestamp of when the card was last updated.

## [Real-time Account Updater](https://docs.evervault.com/api#real-time-account-updater)

The Real-time Account Updater API lets you subscribe cards for real-time account updates. Submit a card number to the [Subscriptions](https://docs.evervault.com/cards/real-time-account-updater) endpoint and Evervault delivers updates to your registered webhook as the card networks push them.

### Endpoints

- post/payments/cards/subscriptions

 [Subscribe a card for real-time account updates](https://docs.evervault.com/api#createAccountUpdaterSubscription)

- post/payments/cards/subscriptions/:subscription\_id/unsubscribe

 [Unsubscribe a card from real-time account updates](https://docs.evervault.com/api#unsubscribeAccountUpdaterSubscription)

- post/payments/cards/subscriptions/:subscription\_id/simulate

 [Simulate an Account Updater Subscription update](https://docs.evervault.com/api#simulateAccountUpdaterSubscription)

## [Subscribe a card for real-time account updates](https://docs.evervault.com/api#createAccountUpdaterSubscription)

Provide an Evervault encrypted or plaintext card number and expiry, and Evervault registers the card with the card networks. When an issuer pushes an update, Evervault delivers a [`real-time.card.updated`](https://docs.evervault.com/api#realTimeCardUpdated) webhook.

Only Visa and Mastercard cards are supported. A card of any other brand is rejected with a `400` status code before the subscription is created.

The response confirms the subscription only; it doesn't return card details. Every update, including one for a card that's already outdated at subscribe time, arrives via webhook. The plaintext card number is never stored or returned.

### Request Body

- **card**Required`object`

 Show properties

 - **number**Required`string`

 The card number. This can be a plaintext card number or a valid Evervault encrypted card number.

 - **expiry**Required`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

### Response Body

A subscription that receives real-time card account updates for a registered card number, via webhook, as they become available from the card networks.

- **id**Required`string`

 The unique identifier for the subscription.

- **status**Required`string`

 The status of the subscription.

 Supported values

 `"active"`

 `"canceled"`

- **createdAt**Required`number`

 The time the subscription was created, in milliseconds since the Unix epoch.

## [Unsubscribe a card from real-time account updates](https://docs.evervault.com/api#unsubscribeAccountUpdaterSubscription)

Unsubscribe a card from real-time account updates. Once unsubscribed, Evervault stops delivering [`real-time.card.updated`](https://docs.evervault.com/api#realTimeCardUpdated) webhooks for the card.

Provide the same encrypted or plaintext card number and expiry you subscribed with. Evervault never stores the card number, so it must be supplied again to unsubscribe the card with the card networks.

### Parameters

- **subscription\_id**Required`string`

 The identifier of the subscription to unsubscribe.

### Request Body

- **card**Required`object`

 Show properties

 - **number**Required`string`

 The card number. This can be a plaintext card number or a valid Evervault encrypted card number.

 - **expiry**Required`object`

 The card expiry date.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

### Response Body

- **id**Required`string`

 The unique identifier for the subscription.

- **status**Required`string`

 The status of the subscription.

 Supported values

 `"active"`

 `"canceled"`

## [Simulate an Account Updater Subscription update](https://docs.evervault.com/api#simulateAccountUpdaterSubscription)

Simulate an asynchronous update for a subscribed card so you can test your webhook integration without waiting for a real push from the card networks. First [subscribe a card](https://docs.evervault.com/api#createAccountUpdaterSubscription), then call this endpoint with the `result` you want to simulate.

Evervault delivers a [`real-time.card.updated`](https://docs.evervault.com/api#realTimeCardUpdated) webhook to your registered endpoint, identical to a production push. The card networks only push a subset of results asynchronously, so this endpoint accepts only the results that can arrive over a webhook.

This endpoint is only available to [Sandbox apps](https://docs.evervault.com/developers/sandbox).

### Parameters

- **subscription\_id**Required`string`

 The identifier of the subscription to simulate an update for.

### Request Body

- **result**Required`string`

 The update to simulate. Accepts only the results the card networks push asynchronously.

 Supported values

 `"new-account-number"`

 `"new-expiry-date"`

 `"account-closed"`

### Response Body

A real-time card account update pushed by the card networks for a subscription. Push updates fire only for actual changes.

- **subscription**Required`string`

 The identifier of the subscription this update belongs to.

- **result**Required`string`

 The type of update pushed by the card networks. Push updates fire only when there is an actual change, so `no-change`, `no-match`, `contact-cardholder`, and opt-out results never appear here.

 Supported values

 `"new-account-number"`

 `"new-expiry-date"`

 `"account-closed"`

- **update**Required`object | null`

 The updated card details. Present on `new-account-number` and `new-expiry-date` results, and `null` on `account-closed`.

 Show properties

 - **card**`object`

 The updated card details.

 Show properties

 - **number**`string`

 The updated card number. Always an Evervault encrypted string, and only present on a `new-account-number` result. The plaintext card number is never returned, so decrypt this value with Evervault if you need the plaintext account number.

 - **expiry**`object`

 The updated expiry date. Present on `new-account-number` and `new-expiry-date` results.

 Show properties

 - **month**Required`string`

 The card expiry month, in MM format (e.g. 12 for December)

 - **year**Required`string`

 The card expiry year, in YY format (e.g. 29 for 2029)

## [Intelligent Retries](https://docs.evervault.com/api#intelligent-retries)

The Intelligent Retries API allows you to manage Intelligent Retries enrolments for a merchant.

### Endpoints

- post/payments/intelligent-retries/onboarding

 [Create an Intelligent Retry Enrolment](https://docs.evervault.com/api#createIntelligentRetriesEnrolment)

- get/payments/intelligent-retries/onboarding/:onboarding\_id

 [Retrieve an Intelligent Retry Enrolment](https://docs.evervault.com/api#getIntelligentRetriesEnrolment)

## [Create an Intelligent Retry Enrolment](https://docs.evervault.com/api#createIntelligentRetriesEnrolment)

Creates an Intelligent Retry Enrolment.

### Request Body

- **merchant**Required`string`

 The ID of the Evervault Merchant being enrolled.

- **network**`string`

 The network to enrol in. Optional. Defaults to 'mastercard'.

- **networkMid**`string`

 The Merchant Identifier (MID) assigned by the merchant's acquirer. Optional.

- **networkTransactionId**`string`

 A transaction ID for a previous payment. Optional. To be supplied when the MID is unknown.

- **description**`string`

 A description of the merchant being enrolled. Optional.

### Response Body

- **id**`string`

 The unique identifier of the enrolment.

- **merchant**Required`string`

 The ID of the Evervault Merchant being enrolled.

- **network**Required`string`

 The network to enrol in. Optional. Defaults to 'mastercard'.

- **networkMid**`string`

 The Merchant Identifier (MID) assigned by the merchant's acquirer. Optional.

- **networkTransactionId**`string`

 A transaction ID for a previous payment. Optional. To be supplied when the MID is unknown.

- **description**`string`

 A description of the merchant being enrolled. Optional.

- **status**Required`string`

 The status of the enrolment.

 Supported values

 `"in-progress"`

 `"success"`

 `"failed"`

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Enrolment was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Enrolment was last updated.

## [Retrieve an Intelligent Retry Enrolment](https://docs.evervault.com/api#getIntelligentRetriesEnrolment)

Retrieves an Intelligent Retry Enrolement by its unique identifier.

### Parameters

- **onboarding\_id**Required`string`

 The unique identifier of the enrolment.

### Response Body

- **id**`string`

 The unique identifier of the enrolment.

- **merchant**Required`string`

 The ID of the Evervault Merchant being enrolled.

- **network**Required`string`

 The network to enrol in. Optional. Defaults to 'mastercard'.

- **networkMid**`string`

 The Merchant Identifier (MID) assigned by the merchant's acquirer. Optional.

- **networkTransactionId**`string`

 A transaction ID for a previous payment. Optional. To be supplied when the MID is unknown.

- **description**`string`

 A description of the merchant being enrolled. Optional.

- **status**Required`string`

 The status of the enrolment.

 Supported values

 `"in-progress"`

 `"success"`

 `"failed"`

- **createdAt**Required`number`

 The exact time, in epoch milliseconds, when this Enrolment was created.

- **updatedAt**`number`

 The exact time, in epoch milliseconds, when this Enrolment was last updated.

## [Pre-Chargeback Alerts](https://docs.evervault.com/api#pre-chargeback-alerts)

Pre-chargeback alerts notify you when a cardholder raises a dispute with their issuer, giving you a window to resolve it before it escalates to a formal chargeback. Configure enrolments via the [Merchants API](https://docs.evervault.com/api#merchants), then retrieve and respond to alerts here. See the [Pre-Chargeback Alerts guide](https://docs.evervault.com/cards/pre-chargeback-alerts) for an overview.

### Endpoints

- get/payments/pre-chargeback-alerts/alerts

 [List Pre-Chargeback Alerts](https://docs.evervault.com/api#listPreChargebackAlerts)

- get/payments/pre-chargeback-alerts/alerts/:alert\_id

 [Retrieve a Pre-Chargeback Alert](https://docs.evervault.com/api#getPreChargebackAlert)

- patch/payments/pre-chargeback-alerts/alerts/:alert\_id

 [Update a Pre-Chargeback Alert](https://docs.evervault.com/api#updatePreChargebackAlert)

- post/payments/pre-chargeback-alerts/simulate-alert

 [Simulate a Pre-Chargeback Alert](https://docs.evervault.com/api#simulatePreChargebackAlert)

- post/payments/pre-chargeback-alerts/merchants/:merchant\_id/rules

 [Create a Pre-Chargeback Rule](https://docs.evervault.com/api#createPreChargebackRule)

- get/payments/pre-chargeback-alerts/merchants/:merchant\_id/rules

 [List Pre-Chargeback Rules](https://docs.evervault.com/api#listPreChargebackRules)

- get/payments/pre-chargeback-alerts/merchants/:merchant\_id/rules/:rule\_id

 [Retrieve a Pre-Chargeback Rule](https://docs.evervault.com/api#getPreChargebackRule)

- patch/payments/pre-chargeback-alerts/merchants/:merchant\_id/rules/:rule\_id

 [Update a Pre-Chargeback Rule](https://docs.evervault.com/api#updatePreChargebackRule)

- delete/payments/pre-chargeback-alerts/merchants/:merchant\_id/rules/:rule\_id

 [Delete a Pre-Chargeback Rule](https://docs.evervault.com/api#deletePreChargebackRule)

## [List Pre-Chargeback Alerts](https://docs.evervault.com/api#listPreChargebackAlerts)

Returns a paginated list of pre-chargeback alerts for your app.

Unknown query parameters are rejected with a `400`.

### Parameters

- **status**`string`

 Filter by alert status.

- **merchantId**`string`

 Filter by Evervault Merchant ID.

- **alertReceivedAtGte**`string`

 Return alerts received on or after this ISO 8601 timestamp (inclusive). Filters on the alert's `createdAt` timestamp; the `alertReceivedAt` naming is kept for compatibility with the legacy alert-network proxy.

- **alertReceivedAtLte**`string`

 Return alerts received on or before this ISO 8601 timestamp (inclusive). Must be greater than or equal to `alertReceivedAtGte` when both are provided. Filters on the alert's `createdAt` timestamp; the `alertReceivedAt` naming is kept for compatibility with the legacy alert-network proxy.

- **sort**`string`

 Sort order for the results. `alertReceivedAt` sorts on the alert's `createdAt` timestamp; the `alertReceivedAt` naming is kept for compatibility with the legacy alert-network proxy. Alerts without an `actionRequiredDeadline` sort last when ascending (`actionRequiredDeadline`) and first when descending (`-actionRequiredDeadline`).

- **limit**`integer`

 Number of results per page.

- **offset**`integer`

 Pagination offset.

### Response Body

- **items**Required`object[]`

 Show item properties

 - **id**Required`string`

 A unique identifier for the alert.

 - **merchantId**Required`string`

 The Evervault Merchant ID associated with the alert.

 - **alertType**Required`string`

 The alert network that originated the alert.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

 - **alertNetworkId**`string | null`

 The alert identifier from the alert network.

 - **status**Required`string`

 The current status of the alert. `ACTION_REQUIRED` only applies to Ethoca alerts.

 Supported values

 `"ACTION_REQUIRED"`

 `"RESOLVED"`

 `"INVALID"`

 - **chargebackReasonCode**`string | null`

 The reason code identifying why the dispute was raised.

 - **transactionAmountInCents**`number | null`

 The disputed transaction amount in cents.

 - **transactionCurrencyCode**`string | null`

 The ISO 4217 currency code of the disputed transaction.

 - **transactionAuthorizedAt**`string | null`

 When the transaction was authorized, as an ISO 8601 timestamp in UTC.

 - **actionRequiredDeadline**`string | null`

 The deadline by which an Ethoca alert must be actioned. After this time the chargeback proceeds regardless of whether you refunded the customer.

 - **transactionAuthorizationCode**`string | null`

 The authorization code for the disputed transaction.

 - **transactionAcquirerReferenceNumber**`string | null`

 The Acquirer Reference Number (ARN). Useful when communicating with your PSP to identify the transaction.

 - **transactionStatementDescriptor**`string | null`

 The descriptor that appeared on the cardholder's statement.

 - **transactionCardBin**`string | null`

 The first 6–11 digits of the card number. Also included in `card.bin`.

 - **card**`object | null`

 Card details for the disputed transaction, when available.

 Show properties

 - **bin**`string | null`

 The BIN/IIN of the card.

 - **lastFour**`string | null`

 The last four digits of the card number.

 - **brand**`string | null`

 The card scheme (for example `VISA` or `MASTERCARD`).

 - **issuer**`string | null`

 The issuing bank name.

 - **transactionRefundOutcome**`string | null`

 Populated when a refund outcome is known. For Verifi RDR, this is set automatically.

 Supported values

 `"REFUNDED"`

 `"NOT_REFUNDED"`

 `null`

 - **transactionNetworkId**`string | null`

 The network transaction identifier, when available.

 - **subscriptionCancelOutcome**`string | null`

 The outcome of a subscription cancellation, when available.

 - **note**`string | null`

 An optional note stored with the alert for your own records.

 - **integrationId**`string | null`

 An optional integration identifier associated with the alert.

 - **integrationTransactionId**`string | null`

 An optional integration transaction identifier associated with the alert.

 - **createdAt**Required`string`

 When the alert was created, as an ISO 8601 timestamp in UTC.

- **count**Required`number`

 The total number of alerts matching the filters.

## [Retrieve a Pre-Chargeback Alert](https://docs.evervault.com/api#getPreChargebackAlert)

Retrieves a pre-chargeback alert by its unique identifier.

### Parameters

- **alert\_id**Required`string`

 The unique identifier of the alert.

### Response Body

A pre-chargeback alert received from Ethoca or Verifi RDR.

- **id**Required`string`

 A unique identifier for the alert.

- **merchantId**Required`string`

 The Evervault Merchant ID associated with the alert.

- **alertType**Required`string`

 The alert network that originated the alert.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

- **alertNetworkId**`string | null`

 The alert identifier from the alert network.

- **status**Required`string`

 The current status of the alert. `ACTION_REQUIRED` only applies to Ethoca alerts.

 Supported values

 `"ACTION_REQUIRED"`

 `"RESOLVED"`

 `"INVALID"`

- **chargebackReasonCode**`string | null`

 The reason code identifying why the dispute was raised.

- **transactionAmountInCents**`number | null`

 The disputed transaction amount in cents.

- **transactionCurrencyCode**`string | null`

 The ISO 4217 currency code of the disputed transaction.

- **transactionAuthorizedAt**`string | null`

 When the transaction was authorized, as an ISO 8601 timestamp in UTC.

- **actionRequiredDeadline**`string | null`

 The deadline by which an Ethoca alert must be actioned. After this time the chargeback proceeds regardless of whether you refunded the customer.

- **transactionAuthorizationCode**`string | null`

 The authorization code for the disputed transaction.

- **transactionAcquirerReferenceNumber**`string | null`

 The Acquirer Reference Number (ARN). Useful when communicating with your PSP to identify the transaction.

- **transactionStatementDescriptor**`string | null`

 The descriptor that appeared on the cardholder's statement.

- **transactionCardBin**`string | null`

 The first 6–11 digits of the card number. Also included in `card.bin`.

- **card**`object | null`

 Card details for the disputed transaction, when available.

 Show properties

 - **bin**`string | null`

 The BIN/IIN of the card.

 - **lastFour**`string | null`

 The last four digits of the card number.

 - **brand**`string | null`

 The card scheme (for example `VISA` or `MASTERCARD`).

 - **issuer**`string | null`

 The issuing bank name.

- **transactionRefundOutcome**`string | null`

 Populated when a refund outcome is known. For Verifi RDR, this is set automatically.

 Supported values

 `"REFUNDED"`

 `"NOT_REFUNDED"`

 `null`

- **transactionNetworkId**`string | null`

 The network transaction identifier, when available.

- **subscriptionCancelOutcome**`string | null`

 The outcome of a subscription cancellation, when available.

- **note**`string | null`

 An optional note stored with the alert for your own records.

- **integrationId**`string | null`

 An optional integration identifier associated with the alert.

- **integrationTransactionId**`string | null`

 An optional integration transaction identifier associated with the alert.

- **createdAt**Required`string`

 When the alert was created, as an ISO 8601 timestamp in UTC.

## [Update a Pre-Chargeback Alert](https://docs.evervault.com/api#updatePreChargebackAlert)

Updates an Ethoca alert after you have taken action with your PSP.

Both fields are optional: `action` notifies Ethoca of the action you took and is what prevents the chargeback from proceeding — omitting it means Ethoca is not notified. `note` is purely informational and is stored for your own records only; it is not sent to Ethoca.

Once actioned, the alert moves to `RESOLVED` status. Alerts that are already `RESOLVED` cannot be actioned again.

### Parameters

- **alert\_id**Required`string`

 The unique identifier of the alert.

### Request Body

- **action**`string`

 The action you took on your PSP. Notifies Ethoca so the chargeback can be stopped.

 Supported values

 `"REFUND"`

 `"CANCEL"`

 `"REFUND_AND_CANCEL"`

 `"ACCEPT_DISPUTE"`

- **note**`string`

 An informational note stored with the alert for your own records. May be up to 1000 characters and must not contain control characters.

### Response Body

A pre-chargeback alert received from Ethoca or Verifi RDR.

- **id**Required`string`

 A unique identifier for the alert.

- **merchantId**Required`string`

 The Evervault Merchant ID associated with the alert.

- **alertType**Required`string`

 The alert network that originated the alert.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

- **alertNetworkId**`string | null`

 The alert identifier from the alert network.

- **status**Required`string`

 The current status of the alert. `ACTION_REQUIRED` only applies to Ethoca alerts.

 Supported values

 `"ACTION_REQUIRED"`

 `"RESOLVED"`

 `"INVALID"`

- **chargebackReasonCode**`string | null`

 The reason code identifying why the dispute was raised.

- **transactionAmountInCents**`number | null`

 The disputed transaction amount in cents.

- **transactionCurrencyCode**`string | null`

 The ISO 4217 currency code of the disputed transaction.

- **transactionAuthorizedAt**`string | null`

 When the transaction was authorized, as an ISO 8601 timestamp in UTC.

- **actionRequiredDeadline**`string | null`

 The deadline by which an Ethoca alert must be actioned. After this time the chargeback proceeds regardless of whether you refunded the customer.

- **transactionAuthorizationCode**`string | null`

 The authorization code for the disputed transaction.

- **transactionAcquirerReferenceNumber**`string | null`

 The Acquirer Reference Number (ARN). Useful when communicating with your PSP to identify the transaction.

- **transactionStatementDescriptor**`string | null`

 The descriptor that appeared on the cardholder's statement.

- **transactionCardBin**`string | null`

 The first 6–11 digits of the card number. Also included in `card.bin`.

- **card**`object | null`

 Card details for the disputed transaction, when available.

 Show properties

 - **bin**`string | null`

 The BIN/IIN of the card.

 - **lastFour**`string | null`

 The last four digits of the card number.

 - **brand**`string | null`

 The card scheme (for example `VISA` or `MASTERCARD`).

 - **issuer**`string | null`

 The issuing bank name.

- **transactionRefundOutcome**`string | null`

 Populated when a refund outcome is known. For Verifi RDR, this is set automatically.

 Supported values

 `"REFUNDED"`

 `"NOT_REFUNDED"`

 `null`

- **transactionNetworkId**`string | null`

 The network transaction identifier, when available.

- **subscriptionCancelOutcome**`string | null`

 The outcome of a subscription cancellation, when available.

- **note**`string | null`

 An optional note stored with the alert for your own records.

- **integrationId**`string | null`

 An optional integration identifier associated with the alert.

- **integrationTransactionId**`string | null`

 An optional integration transaction identifier associated with the alert.

- **createdAt**Required`string`

 When the alert was created, as an ISO 8601 timestamp in UTC.

## [Simulate a Pre-Chargeback Alert](https://docs.evervault.com/api#simulatePreChargebackAlert)

Simulates an incoming pre-chargeback alert so you can test your webhook handler and alert-processing logic. This endpoint is only available for [Sandbox Apps](https://docs.evervault.com/developers/sandbox).

The `merchantId` must belong to a merchant that has already been enrolled in pre-chargeback alerts. All other fields are optional.

### Request Body

- **merchantId**Required`string`

 The Evervault Merchant ID to simulate an alert for.

- **status**`string`

 The simulated alert status.

 Supported values

 `"ACTION_REQUIRED"`

 `"RESOLVED"`

 `"INVALID"`

- **cardScheme**`string`

 The card scheme for the simulated alert.

 Supported values

 `"VISA"`

 `"MASTERCARD"`

 `"MAESTRO"`

 `"AMEX"`

 `"DISCOVER"`

 `"JCB"`

 `"DINERS_CLUB"`

 `"UNIONPAY"`

 `"RUPAY"`

 `"INTERAC"`

 `"MIR"`

 `"OTHER"`

- **amountInCents**`number`

 The disputed amount in cents. Must be a positive integer when supplied.

- **currencyCode**`string`

 A valid ISO 4217 currency code.

- **transactionRefundOutcome**`string`

 The refund outcome. May only be supplied when `status` is `RESOLVED`.

 Supported values

 `"REFUNDED"`

 `"NOT_REFUNDED"`

- **transactionAcquirerReferenceNumber**`string`

 The ARN for the simulated transaction. Must be exactly 23 characters.

- **transactionAuthorizationCode**`string`

 The authorization code for the simulated transaction. Must be exactly 6 characters.

### Response Body

A pre-chargeback alert received from Ethoca or Verifi RDR.

- **id**Required`string`

 A unique identifier for the alert.

- **merchantId**Required`string`

 The Evervault Merchant ID associated with the alert.

- **alertType**Required`string`

 The alert network that originated the alert.

 Supported values

 `"ETHOCA_ALERT"`

 `"VERIFI_RDR"`

- **alertNetworkId**`string | null`

 The alert identifier from the alert network.

- **status**Required`string`

 The current status of the alert. `ACTION_REQUIRED` only applies to Ethoca alerts.

 Supported values

 `"ACTION_REQUIRED"`

 `"RESOLVED"`

 `"INVALID"`

- **chargebackReasonCode**`string | null`

 The reason code identifying why the dispute was raised.

- **transactionAmountInCents**`number | null`

 The disputed transaction amount in cents.

- **transactionCurrencyCode**`string | null`

 The ISO 4217 currency code of the disputed transaction.

- **transactionAuthorizedAt**`string | null`

 When the transaction was authorized, as an ISO 8601 timestamp in UTC.

- **actionRequiredDeadline**`string | null`

 The deadline by which an Ethoca alert must be actioned. After this time the chargeback proceeds regardless of whether you refunded the customer.

- **transactionAuthorizationCode**`string | null`

 The authorization code for the disputed transaction.

- **transactionAcquirerReferenceNumber**`string | null`

 The Acquirer Reference Number (ARN). Useful when communicating with your PSP to identify the transaction.

- **transactionStatementDescriptor**`string | null`

 The descriptor that appeared on the cardholder's statement.

- **transactionCardBin**`string | null`

 The first 6–11 digits of the card number. Also included in `card.bin`.

- **card**`object | null`

 Card details for the disputed transaction, when available.

 Show properties

 - **bin**`string | null`

 The BIN/IIN of the card.

 - **lastFour**`string | null`

 The last four digits of the card number.

 - **brand**`string | null`

 The card scheme (for example `VISA` or `MASTERCARD`).

 - **issuer**`string | null`

 The issuing bank name.

- **transactionRefundOutcome**`string | null`

 Populated when a refund outcome is known. For Verifi RDR, this is set automatically.

 Supported values

 `"REFUNDED"`

 `"NOT_REFUNDED"`

 `null`

- **transactionNetworkId**`string | null`

 The network transaction identifier, when available.

- **subscriptionCancelOutcome**`string | null`

 The outcome of a subscription cancellation, when available.

- **note**`string | null`

 An optional note stored with the alert for your own records.

- **integrationId**`string | null`

 An optional integration identifier associated with the alert.

- **integrationTransactionId**`string | null`

 An optional integration transaction identifier associated with the alert.

- **createdAt**Required`string`

 When the alert was created, as an ISO 8601 timestamp in UTC.

## [Create a Pre-Chargeback Rule](https://docs.evervault.com/api#createPreChargebackRule)

Creates a Verifi RDR refund rule for a merchant. The merchant must already be enrolled in Verifi RDR. A merchant has at most one rule — creating a second rule is rejected with a `400`.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

### Request Body

- **type**Required`string`

 The rule type. Currently only `AMOUNT` is supported.

 Supported values

 `"AMOUNT"`

- **parameters**Required`object`

 The rule parameters.

 Show properties

 - **operator**Required`string`

 The comparison operator applied to the disputed amount.

 Supported values

 `"GREATER_THAN"`

 `"GREATER_THAN_OR_EQUAL"`

 `"LESS_THAN"`

 `"LESS_THAN_OR_EQUAL"`

 `"EQUAL"`

 `"NOT_EQUAL"`

 - **currencyCode**Required`string`

 The currency used for rule evaluation. Only `USD` is supported.

 Supported values

 `"USD"`

 - **amountInCents**Required`number`

 The threshold amount in cents.

### Response Body

A Verifi RDR refund rule that controls which alerts Evervault automatically refunds for a merchant.

- **id**Required`string`

 A unique identifier for the rule.

- **type**Required`string`

 The rule type. Currently only `AMOUNT` is supported.

 Supported values

 `"AMOUNT"`

- **outcome**Required`string`

 The action taken when the rule matches. Currently always `REFUND`.

 Supported values

 `"REFUND"`

- **parameters**Required`object`

 The rule parameters. Replaced entirely on update (not merged).

 Show properties

 - **operator**Required`string`

 The comparison operator applied to the disputed amount.

 Supported values

 `"GREATER_THAN"`

 `"GREATER_THAN_OR_EQUAL"`

 `"LESS_THAN"`

 `"LESS_THAN_OR_EQUAL"`

 `"EQUAL"`

 `"NOT_EQUAL"`

 - **currencyCode**Required`string`

 The currency used for rule evaluation. Only `USD` is supported. Convert non-USD thresholds to USD yourself before creating the rule.

 Supported values

 `"USD"`

 - **amountInCents**Required`number`

 The threshold amount in cents against which the disputed amount is compared.

- **createdAt**Required`string`

 When the rule was created, as an ISO 8601 timestamp in UTC.

## [List Pre-Chargeback Rules](https://docs.evervault.com/api#listPreChargebackRules)

Returns the Verifi RDR refund rules for a merchant as a JSON array. A merchant has at most one rule, so this array contains zero or one item. Unlike the alerts list, the response is a bare array, not wrapped in an `{ items, count }` object.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

### Response Body

Type

`object[]`

## [Retrieve a Pre-Chargeback Rule](https://docs.evervault.com/api#getPreChargebackRule)

Retrieves a Verifi RDR refund rule by its unique identifier.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

- **rule\_id**Required`string`

 The unique identifier of the rule.

### Response Body

A Verifi RDR refund rule that controls which alerts Evervault automatically refunds for a merchant.

- **id**Required`string`

 A unique identifier for the rule.

- **type**Required`string`

 The rule type. Currently only `AMOUNT` is supported.

 Supported values

 `"AMOUNT"`

- **outcome**Required`string`

 The action taken when the rule matches. Currently always `REFUND`.

 Supported values

 `"REFUND"`

- **parameters**Required`object`

 The rule parameters. Replaced entirely on update (not merged).

 Show properties

 - **operator**Required`string`

 The comparison operator applied to the disputed amount.

 Supported values

 `"GREATER_THAN"`

 `"GREATER_THAN_OR_EQUAL"`

 `"LESS_THAN"`

 `"LESS_THAN_OR_EQUAL"`

 `"EQUAL"`

 `"NOT_EQUAL"`

 - **currencyCode**Required`string`

 The currency used for rule evaluation. Only `USD` is supported. Convert non-USD thresholds to USD yourself before creating the rule.

 Supported values

 `"USD"`

 - **amountInCents**Required`number`

 The threshold amount in cents against which the disputed amount is compared.

- **createdAt**Required`string`

 When the rule was created, as an ISO 8601 timestamp in UTC.

## [Update a Pre-Chargeback Rule](https://docs.evervault.com/api#updatePreChargebackRule)

Updates a Verifi RDR refund rule. A rule's `type` cannot be changed — only its `parameters`. `parameters` is replaced, not merged, so send the complete object (`operator`, `currencyCode`, `amountInCents`). Omitting `parameters` entirely is a no-op — the rule is returned unchanged.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

- **rule\_id**Required`string`

 The unique identifier of the rule.

### Request Body

- **parameters**`object`

 The complete rule parameters. Replaces the existing parameters entirely.

 Show properties

 - **operator**Required`string`

 Supported values

 `"GREATER_THAN"`

 `"GREATER_THAN_OR_EQUAL"`

 `"LESS_THAN"`

 `"LESS_THAN_OR_EQUAL"`

 `"EQUAL"`

 `"NOT_EQUAL"`

 - **currencyCode**Required`string`

 Supported values

 `"USD"`

 - **amountInCents**Required`number`

### Response Body

A Verifi RDR refund rule that controls which alerts Evervault automatically refunds for a merchant.

- **id**Required`string`

 A unique identifier for the rule.

- **type**Required`string`

 The rule type. Currently only `AMOUNT` is supported.

 Supported values

 `"AMOUNT"`

- **outcome**Required`string`

 The action taken when the rule matches. Currently always `REFUND`.

 Supported values

 `"REFUND"`

- **parameters**Required`object`

 The rule parameters. Replaced entirely on update (not merged).

 Show properties

 - **operator**Required`string`

 The comparison operator applied to the disputed amount.

 Supported values

 `"GREATER_THAN"`

 `"GREATER_THAN_OR_EQUAL"`

 `"LESS_THAN"`

 `"LESS_THAN_OR_EQUAL"`

 `"EQUAL"`

 `"NOT_EQUAL"`

 - **currencyCode**Required`string`

 The currency used for rule evaluation. Only `USD` is supported. Convert non-USD thresholds to USD yourself before creating the rule.

 Supported values

 `"USD"`

 - **amountInCents**Required`number`

 The threshold amount in cents against which the disputed amount is compared.

- **createdAt**Required`string`

 When the rule was created, as an ISO 8601 timestamp in UTC.

## [Delete a Pre-Chargeback Rule](https://docs.evervault.com/api#deletePreChargebackRule)

Deletes a Verifi RDR refund rule. Deleting a rule restores the default behaviour: all Verifi alerts for that merchant are refunded. Delete is not idempotent — retrying a successful delete will not return `204`.

### Parameters

- **merchant\_id**Required`string`

 The unique identifier of the merchant.

- **rule\_id**Required`string`

 The unique identifier of the rule.

## [Webhook Events](https://docs.evervault.com/api#webhook-events)

Webhook Events are notifications triggered by specific operations to which you can subscribe, allowing you to be alerted when those operations occur. These events might include scenarios such as a Network Token being updated, a successful 3DS session, or the completion of a function deployment. Each event is categorized by a type that defines the nature of the event, along with associated data relevant to that event.

function.run.completedThis event is triggered when a function run is completed.

function.deployment.startedThis event is triggered when a function deployment is started.

function.deployment.updatedThis event is triggered when a function deployment is updated.

function.deployment.finishedThis event is triggered when a function deployment is finished.

payments.merchant.updatedOccurs when a merchant is updated.

payments.network-token.updatedOccurs when a Network Token is updated.

payments.card.updatedOccurs when a Card is updated.

real-time.card.updatedOccurs when the card networks push a real-time update for a subscribed card account.

payments.3ds-session.successTriggered when a 3DS session is successfully authenticated.

payments.3ds-session.failureTriggered when a 3DS session fails authentication.

payments.pre-chargeback-alert.receivedTriggered when Evervault receives a new pre-chargeback alert for your app. The \`data\` field contains the full Pre-Chargeback Alert object.

payments.pre-chargeback-enrolment-status.updatedTriggered when a pre-chargeback enrolment's status changes — for example when a network activates the enrolment or flags a descriptor for review. The \`data\` field contains a Pre-Chargeback Enrolment Status object.

enclave.deployment.startedThis event is triggered when a enclave deployment is started.

enclave.deployment.updatedThis event is triggered when a enclave deployment is updated.

enclave.deployment.finishedThis event is triggered when a enclave deployment is finished.

audit-log.eventTriggered when something is changed inside your team or app.

## [Create a Webhook Endpoint](https://docs.evervault.com/api#createWebhookEndpoint)

Create a Webhook Endpoint

### Request Body

- **url**Required`string`

 The URL of the Webhook Endpoint.

- **events**Required`string[]`

 A list of Events that the Webhook Endpoint should subscribe to.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

### Response Body

- **id**`string`

 A unique identifier representing a specific Webhook Endpoint.

- **url**`string`

 The URL of the Webhook Endpoint.

- **events**`string[]`

 A list of Events that the Webhook Endpoint is subscribed to. The Webhook will receive a POST request when any of these Events occur.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was created.

- **updatedAt**`number | null`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was last updated.

## [List all Webhook Endpoints](https://docs.evervault.com/api#listWebhookEndpoints)

Lists all Webhook Endpoints

### Parameters

- **limit**`integer`

 The maximum number of Webhook Endpoints to return (Default is 10).

- **startingAfter**`string`

 The identifier of the last Webhook Endpoint in the previous page of results.

### Response Body

- **data**`object[]`

 Show item properties

 - **id**`string`

 A unique identifier representing a specific Webhook Endpoint.

 - **url**`string`

 The URL of the Webhook Endpoint.

 - **events**`string[]`

 A list of Events that the Webhook Endpoint is subscribed to. The Webhook will receive a POST request when any of these Events occur.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

 - **createdAt**`number`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was created.

 - **updatedAt**`number | null`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was last updated.

- **hasMore**`boolean`

 Indicates whether there are more Webhook Endpoints to retrieve.

## [Retrieve a Webhook Endpoint](https://docs.evervault.com/api#getWebhookEndpoint)

Retrieves a Webhook Endpoint

### Parameters

- **webhook\_endpoint\_id**Required`string`

 The identifier of the Webhook Endpoint to retrieve.

### Response Body

- **id**`string`

 A unique identifier representing a specific Webhook Endpoint.

- **url**`string`

 The URL of the Webhook Endpoint.

- **events**`string[]`

 A list of Events that the Webhook Endpoint is subscribed to. The Webhook will receive a POST request when any of these Events occur.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was created.

- **updatedAt**`number | null`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was last updated.

## [Update a Webhook Endpoint](https://docs.evervault.com/api#updateWebhookEndpoint)

Updates a Webhook Endpoint

### Parameters

- **webhook\_endpoint\_id**Required`string`

 The identifier of the Webhook Endpoint to update.

### Request Body

- **events**Required`string[]`

 A list of Events that the Webhook Endpoint should subscribe to.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

### Response Body

- **id**`string`

 A unique identifier representing a specific Webhook Endpoint.

- **url**`string`

 The URL of the Webhook Endpoint.

- **events**`string[]`

 A list of Events that the Webhook Endpoint is subscribed to. The Webhook will receive a POST request when any of these Events occur.

 Supported item values

 `"*"`

 All events

 `"function.run.completed"`

 An asynchronous Function Run was completed

 `"function.deployment.started"`

 A Function Deployment was started

 `"function.deployment.updated"`

 A Function Deployment was updated

 `"function.deployment.finished"`

 A Function Deployment was finished

 `"enclave.deployment.started"`

 An Enclave Deployment was started

 `"enclave.deployment.updated"`

 An Enclave Deployment was updated

 `"enclave.deployment.finished"`

 An Enclave Deployment was finished

 `"audit-log.event"`

 An Audit Log Event was triggered

 `"payments.network-token.updated"`

 A Network Token was updated

 `"payments.merchant.updated"`

 A Merchant was updated

 `"payments.card.updated"`

 A Card was updated

 `"real-time.card.updated"`

 A subscribed card was updated by the card networks

 `"payments.3ds-session.success"`

 A 3DS Session was successful

 `"payments.3ds-session.failure"`

 A 3DS Session failed

 `"payments.intelligent-retries.signal"`

 An Intelligent Retries Signal was triggered

 `"payments.pre-chargeback-alert.received"`

 A Pre-Chargeback Alert was received

 `"payments.pre-chargeback-enrolment-status.updated"`

 A Pre-Chargeback Enrolment status was updated

- **createdAt**`number`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was created.

- **updatedAt**`number | null`

 The exact time, in epoch milliseconds, when this Webhook Endpoint was last updated.

## [Delete a Webhook Endpoint](https://docs.evervault.com/api#deleteWebhookEndpoint)

Delete a Webhook Endpoint

### Parameters

- **webhook\_endpoint\_id**Required`string`

 The identifier of the Webhook Endpoint to delete.