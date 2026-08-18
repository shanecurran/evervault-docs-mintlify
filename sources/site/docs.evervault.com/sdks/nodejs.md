# Source: https://docs.evervault.com/sdks/nodejs

# Node.js

Node.js

[GitHub](https://github.com/evervault/evervault-node) [NPM](https://www.npmjs.com/package/@evervault/sdk)

Encrypting/Decrypting data with our backend SDKs may expose you to greater compliance burden because your server needs to handle plaintext data. Instead, we recommend using [Relay](https://docs.evervault.com/relay) or our [Client-Side SDKs](https://docs.evervault.com/sdks) to encrypt data.

## [Getting started](https://docs.evervault.com/sdks/node#getting-started)

---

### [Install the SDK](https://docs.evervault.com/sdks/node#install-the-sdk)

---

First, let's install the Evervault SDK using your package manager of choice.

npmyarnpnpm

```bash
1npm install @evervault/sdk
```

### [Initialize the SDK](https://docs.evervault.com/sdks/node#initialize-the-sdk)

---

Now, let's initialize the SDK using our app's ID and our app's API key. If you don't have an API key yet, you can get one by creating an App in the [Evervault Dashboard](https://app.evervault.com).

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
```

## [Relay proxies](https://docs.evervault.com/sdks/node#relay-proxies)

---

SDKs that support using proxies can be configured to use Relay, use the `createRelayHttpsAgent()` function to return a pre-configured `HTTPSProxyAgent`. The Agent will use the HTTP CONNECT protocol to establish a connection to Relay. Below is how you would configure Relay with the Stripe Node.js SDK.

```javascript
1const httpsAgent = evervault.createRelayHttpsAgent();
2
3const stripe = Stripe("sk_test_...", {
4  maxNetworkRetries: 1,
5  httpAgent: httpsAgent,
6  timeout: 1000,
7  host: "api.example.com",
8  port: 123,
9  telemetry: true,
10});
```

The `HTTPSProxyAgent` can also be used with popular HTTP clients like [axios](https://github.com/axios/axios). Its important to note that the URL of the request is not the Relay URL but the URL of the target.

```javascript
1// Send a singular request with encrypted data to a third-party API
2const httpsAgent = evervault.createRelayHttpsAgent();
3const payload = { sensitiveField: "sensitive value" };
4const response = await axios.post("https://example.com", payload, {
5  httpsAgent,
6  headers: {
7    "Content-Type": "application/json",
8  },
9});
```

## [Reference](https://docs.evervault.com/sdks/node#reference)

---

### [Evervault](https://docs.evervault.com/sdks/node#evervault)

---

You have to pass your app's ID and API key to initialize the SDK. You can also pass an `options` object with additional configuration settings.

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
```

#### Parameters

- **appId**Required`String`

 Your Evervault App's ID.

- **apiKey**Required`String`

 Your Evervault app's API key.

- **options**`Object`

 An optional configuration object.

 Show properties

 - **options.httpAgent**`http.Agent`

 A custom Node.js [HTTP Agent](https://nodejs.org/api/http.html#class-httpagent) used for all outbound HTTP SDK requests. This can be used for local development or testing if you need to mock responses from Evervault, but don't use it in production systems.

 - **options.httpsAgent**`https.Agent`

 A custom Node.js [HTTPS Agent](https://nodejs.org/api/https.html#class-httpsagent) used for all outbound HTTPS SDK requests. Use this when you need granular control over networking behavior, such as connection pooling, keep-alive settings, or routing requests through an HTTP proxy. When omitted, the SDK uses the default global agent.

#### [Using a custom agent](https://docs.evervault.com/sdks/node#using-a-custom-agent)

---

You can pass a custom agent to control connection behavior for all requests made by the SDK. This is useful for scenarios such as connection pooling with `keepAlive`, or routing SDK traffic through a corporate proxy.

```javascript
1const https = require("https");
2const Evervault = require("@evervault/sdk");
3
4// Keep connections alive to reduce latency on subsequent requests
5const agent = new https.Agent({ keepAlive: true });
6
7const evervault = new Evervault("<APP_ID>", "<API_KEY>", { httpsAgent: agent });
```

To route SDK requests through an HTTP proxy, use a proxy agent library such as [https-proxy-agent](https://www.npmjs.com/package/https-proxy-agent).

```javascript
1const { HttpsProxyAgent } = require("https-proxy-agent");
2const Evervault = require("@evervault/sdk");
3
4const agent = new HttpsProxyAgent("https://proxy.example.com:8080");
5
6const evervault = new Evervault("<APP_ID>", "<API_KEY>", { httpsAgent: agent });
```

### [encrypt()](https://docs.evervault.com/sdks/node#encrypt)

---

Encrypts data using [Evervault Encryption](https://docs.evervault.com/developers/evervault-encryption).

To encrypt strings using the Node.js SDK, simply pass a String or an Object into the evervault.encrypt() function. To encrypt a file, pass a `Buffer`.

The encrypted data can be stored in your database or file storage as normal. Evervault Strings can be used across all of our products. Evervault File Encryption is currently in Beta, and files can only be decrypted with [Relay](https://docs.evervault.com/relay).

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
3
4// encrypt a string
5const encrypted = await evervault.encrypt("Hello, world!");
6
7// encrypt a file
8const fileContents = fs.readFileSync("<input-file>");
9const encryptedFile = await evervault.encrypt(fileContents);
10fs.writeFileSync("<output-file>", encryptedFile);
```

#### Parameters

- **data**Required`String | Boolean | Number | Object | Buffer`

 The data to encrypt.

### [decrypt()](https://docs.evervault.com/sdks/node#decrypt)

---

Decrypts data previously encrypted with the `encrypt()` function or through [Relay](https://docs.evervault.com/relay). An API key with the `decrypt` permission must be used to perform this operation.

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
3
4const encrypted = await evervault.encrypt("Hello, world!");
5const decrypted = await evervault.decrypt(encrypted);
6console.log(decrypted);
7// Hello, world!
```

#### Parameters

- **data**Required`String | Object | Buffer`

 The data to decrypt.

#### PCI Compliance

Decrypting data with our backend SDKs is not available if you are part of the PCI or HIPAA compliance use cases. Instead you can:

- Use [Relay](https://docs.evervault.com/relay) to decrypt data before it reaches third-party services.
- Use [Functions](https://docs.evervault.com/functions) or [Enclaves](https://docs.evervault.com/enclaves) to process encrypted data.

### [createClientSideDecryptToken()](https://docs.evervault.com/sdks/node#createclientsidedecrypttoken)

---

Client Side Decrypt Tokens are versatile and short-lived tokens that frontend applications can utilise to decrypt data previously encrypted through Evervault. Client Side Decrypt Tokens are restricted to specific payloads.

By default, a Client Side Decrypt Token will live for 5 minutes into the future. The maximum time to live of the token is 10 minutes into the future.

```javascript
1const encryptedData = await evervault.encrypt("foo");
2const now = new Date();
3const timeInFiveMinutes = now.setMinutes(now.getMinutes() + 5);
4
5const token = await evervault.createClientSideDecryptToken(
6  encryptedData,
7  timeInFiveMinutes
8);
```

#### Parameters

- **payload**Required`String | Object | Buffer`

 The payload containing the encrypted data that the token will be used to decrypt.

- **timeToLive**`Number`

 The time the token will expire. Defaults to 5 minutes in the future.

### [run()](https://docs.evervault.com/sdks/node#run)

---

Lets you invoke an Evervault [Function](https://docs.evervault.com/functions) with a given payload.

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
3
4const result = await evervault.functions.run("hello-function", {
5  name: "Claude Shannon",
6  ssn: "ev:encrypted_string",
7});
```

#### Parameters

- **functionName**Required`String`

 The name of the function to invoke.

- **data**Required`Object`

 The payload to pass to the function.

Successful Function runs will return an object containing a Function Run ID and the result from your Function in the following format:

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

### [createRunToken()](https://docs.evervault.com/sdks/node#createruntoken)

---

Creates a single use, time bound token (5 minutes) for invoking an Evervault [Function](https://docs.evervault.com/functions) with a given payload. Run Tokens can be used to invoke an Evervault Function client-side without providing a sensitive API Key.

```javascript
1const Evervault = require("@evervault/sdk");
2const evervault = new Evervault("<APP_ID>", "<API_KEY>");
3
4const runToken = await evervault.createRunToken("hello-function", {
5  name: "Claude Shannon",
6  ssn: "ev:encrypted_string",
7});
```

#### Parameters

- **functionName**Required`String`

 The name of the function to invoke.

- **data**`Object`

 The data you want to send to the function. If not provided, a run token will be created, and the payload will not be validated when the function is executed.

When you create a Run Token, the SDK will return a JSON object containing your token.

```json
1{
2  "token": "eyJhbGciOiJSUzI1NiIsInR5cCI6IkpXVCIsInZlciI6IjAuMCJ9.eyJhcHBVdWlkIjoiYXBwX2RmZGE3MmUwMTZiMCIsImZ1bmN0aW9uTmFtZSI6ImhlbGxvLWZ1bmN0aW9uIiwicnVuSWQiOiI0YjI4ZjMzZS1lNzY2LTQyNjgtYjZmNi01MmM2ZDNlZjBkM2MiLCJleHAiOjE3NjcyMjU2MDB9.gCiFw7UJ8gjZfeXNEaqX4H1Y9HBX9avjioZ4yDU8PTtmGT4QTzVOhnDV46v_yyXLxpO1BgzoBRpYbLciiW1_QXSLmx6cCuJy4vHUZwssHT13vB7AXIl_88Ab5R7w9vpOQIDoCjhPVWJsolwUiiGh_5yE4wGv6WPTIfSv249_hpJLMz3AAffXUckiLPxFporY73KXtTANQH_zniivB91KdBnyGhle7gTs1EXWLqpdMIrqOz9cmoXU31DGd-AgeMzM082s_XtdCFq7FNLLtg6Nx8Mx8Bjl0cKV41R-jbTpHSXxutLX-PSDmWn5wSqDhlQoEWdTLsoS6xp7qhZ2urYyYg"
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

### [enableOutboundRelay()](https://docs.evervault.com/sdks/node#enableoutboundrelay)

---

We recommend using the `createRelayHttpsAgent()` function instead of this function if the SDK you are using supports proxy agents.

Automatically configures your application to proxy requests through Relay when making requests to domains you have configured Relays for inside of the Evervault Dashboard. See [Relay](https://docs.evervault.com/relay) to learn more.

```javascript
1await evervault.enableOutboundRelay();
```

#### Parameters

- **options.decryptionDomains**`String[]`

 Requests sent to any of the domains listed will be proxied through Relay. This will override the configuration created in the Evervault dashboard.

- **options.debugRequests**`Boolean`

 Output request domains and whether they were sent through Relay.

### [createRelayHttpsAgent()](https://docs.evervault.com/sdks/node#createrelayhttpsagent)

---

The HTTPSProxyAgent allows for more granular control over what requests gets sent through Relay. This can be passed to any client that supports the [Node.js Agent](https://nodejs.org/api/http.html#class-httpagent) as a parameter.

```javascript
1const axios = require("axios");
2const httpsAgent = evervault.createRelayHttpsAgent();
3const payload = { sensitiveField: "sensitive value" };
4const response = await axios.post("https://example.com", payload, {
5  httpsAgent,
6  headers: {
7    "Content-Type": "application/json",
8  },
9});
```

### [createEnclaveHttpsAgent()](https://docs.evervault.com/sdks/node#createenclavehttpsagent)

---

Returns a HTTPS Agent which can be used to attest all TLS connections to your Evervault Enclave. See Enclave's [TLS Attestation](https://docs.evervault.com/enclaves#attestation) to learn more.

```javascript
1const AttestationBindings = require("@evervault/attestation-bindings");
2
3const enclaveHttpsAgent = await evervault.createEnclaveHttpsAgent(
4  {},
5  AttestationBindings
6);
7
8const response = await axios.post(
9  "https://my-enclave.my-app.enclave.evervault.com",
10  encrypted,
11  {
12    httpsAgent: enclaveHttpsAgent,
13  }
14);
```

#### Parameters

- **enclaveAttestationData**`Object`

 A mapping of Enclave names to their PCRs or Callbacks which resolve to PCRs. This is optional. When included, the connection will only be attested when the PCRs match exactly. The provided data can be either a single Object, or an Array of Objects to allow roll-over between different sets of PCRs. If not provided, the attestation doc and its signature will be validated but the PCRs will be ignored.

 Show properties

 - **enclaveAttestationData.\[enclaveName\].pcr0**`String`

 The PCR0 to use when attesting the given Enclave. Defaults to undefined.

 - **enclaveAttestationData.\[enclaveName\].pcr1**`String`

 The PCR1 to use when attesting the given Enclave. Defaults to undefined.

 - **enclaveAttestationData.\[enclaveName\].pcr2**`String`

 The PCR2 to use when attesting the given Enclave. Defaults to undefined.

 - **enclaveAttestationData.\[enclaveName\].pcr8**`String`

 The PCR8 to use when attesting the given Enclave. Defaults to undefined.

- **evervaultAttestationBindings**

 The Evervault Attestation Bindings distributed as `@evervault/attestation-bindings` on npm. For testing, you can provide a mock object with a single async attestEnclave function.

#### [Using static PCRs](https://docs.evervault.com/sdks/node#using-static-pcrs)

---

The most simple way to set up your Evervault client to attest Enclaves is to provide hardcoded PCRs. This approach is not recommended for production deployments, as your clients will fall out of sync from the Enclave during deployments.

```javascript
1const AttestationBindings = require("@evervault/attestation-bindings");
2const enclaveHttpsAgent = await evervault.createEnclaveHttpsAgent({
3  "my-enclave": {
4    pcr0: "...",
5    pcr1: "...",
6    pcr2: "...",
7    pcr8: "...",
8  },
9  AttestationBindings,
10});
```

#### [Using the Evervault API as a PCR Provider](https://docs.evervault.com/sdks/node#using-the-evervault-api-as-a-pcr-provider)

---

The Evervault API exposes an endpoint to retrieve the PCRs for all active deployments of an Enclave. This can be used to keep your Client in sync with your Enclave across deployments.

```javascript
1const AttestationBindings = require("@evervault/attestation-bindings");
2const axios = require("axios");
3
4async function resolveEnclavePCRsFromEvervaultAPI() {
5  const { data: responseBody } = await axios.get(
6    "https://api.evervault.com/enclaves/my-enclave/attestation",
7    {
8      headers: {
9        "x-evervault-app-id": "app_1234", // replace with your app uuid
10      },
11    }
12  );
13  /**
14   * The API Responds with the enclave attestation under the top level data key:
15   * { "data": [{ "pcr0": "...",  ... }] }
16   */
17  return responseBody.data;
18}
19
20const enclaveHttpsAgent = await evervault.createEnclaveHttpsAgent(
21  {
22    "my-enclave": resolveEnclavePCRsFromEvervaultAPI,
23  },
24  AttestationBindings
25);
```