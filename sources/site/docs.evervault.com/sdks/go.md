# Source: https://docs.evervault.com/sdks/go

# Go

Go

[GitHub](https://github.com/evervault/evervault-go)

Encrypting/Decrypting data with our backend SDKs may expose you to greater compliance burden because your server needs to handle plaintext data. Instead, we recommend using [Relay](https://docs.evervault.com/relay) or our [Client-Side SDKs](https://docs.evervault.com/sdks) to encrypt data.

## [Getting started](https://docs.evervault.com/sdks/go#getting-started)

---

### [Install the SDK](https://docs.evervault.com/sdks/go#install-the-sdk)

---

```bash
1go get github.com/evervault/evervault-go
```

### [Initialize the SDK](https://docs.evervault.com/sdks/go#initialize-the-sdk)

---

Now, let's initialize the SDK using our App's ID and API key. If you don't have one yet, you can get one by creating an App in the [Evervault Dashboard](https://app.evervault.com).

```go
1import "github.com/evervault/evervault-go"
2
3evClient, err := evervault.MakeClient("<APP_ID>", "<API_KEY>")
```

### [Encrypt a string](https://docs.evervault.com/sdks/go#encrypt-a-string)

---

Now that the SDK is initialized, we can encrypt a string.

```go
1encrypted := evClient.Encrypt("Hello, world!");
```

## [Connecting to an Enclave](https://docs.evervault.com/sdks/go#connecting-to-an-enclave)

---

The returned client will be configured to connect to the Enclave and attest the connection on each request with the pcrs provided.

```go
1enclaveURL = "my-enclave.<APP_UUID>.enclave.evervault.com"
2expectedPCRs := evervault.PCRs{PCR8: "..."}
3
4enclaveClient, err := evClient.EnclaveClient(
5    enclaveURL,
6    []evervault.PCRs{expectedPCRs}
7)
8
9if err != nil {
10    log.Fatal(err)
11}
12
13payload, err := json.Marshal(fmt.Sprintf(`{"encrypted": "%s"}`, encrypted))
14if err != nil {
15    log.Fatal(err)
16}
17
18req, _ := http.NewRequest(
19    http.MethodPost,
20    fmt.Sprintf("https://%s/", enclaveURL
21    ),
22    bytes.NewBuffer(payload)
23)
24req.Close = true
25req.Header.Set("API-KEY", "<API_KEY>")
26req.Header.Set("Content-Type", "application/json; charset=UTF-8")
27
28resp, err := enclaveClient.Do(req)
```

To keep your clients in sync with your Enclave across deployments, you can use the `EnclaveClientWithProvider`. This allows you to define a callback function which returns a list of PCRs. This can be used to load the latest set of PCRs for your Deployed Enclave from a trusted source without a redeploy of your client.

```go
1import (
2    "github.com/evervault/evervault-go",
3    "github.com/evervault/evervault-go/attestation"
4)
5
6evClient, err := evervault.MakeClient("<APP_ID>", "<API_KEY>")
7if err != nil {
8    log.Fatal(err)
9}
10
11enclaveURL = "my-enclave.<APP_UUID>.enclave.evervault.com"
12expectedPCRs := attestation.PCRs{PCR8: "..."}
13
14func GetPCRsFromApi() ([]attestation.PCRs, error) {
15  // Logic to load PCRs from an API/CDN etc.
16  return pcrs, nil
17}
18
19enclaveClient, err := evClient.EnclaveClientWithProvider(enclaveURL, GetPCRsFromApi)
20if err != nil {
21    log.Fatal(err)
22}
23
24payload, err := json.Marshal(fmt.Sprintf(`{"encrypted": "%s"}`, encrypted))
25if err != nil {
26    log.Fatal(err)
27}
28
29req, _ := http.NewRequest(
30    http.MethodPost,
31    fmt.Sprintf("https://%s/", enclaveURL),
32    bytes.NewBuffer(payload)
33)
34req.Close = true
35req.Header.Set("API-KEY", "<API_KEY>")
36req.Header.Set("Content-Type", "application/json; charset=UTF-8")
37
38resp, err := enclaveClient.Do(req)
```

## [Reference](https://docs.evervault.com/sdks/go#reference)

---

The full reference is available on [Go pkg](https://pkg.go.dev/github.com/evervault/evervault-go).

### [Encrypt](https://docs.evervault.com/sdks/go#encrypt)

---

Encrypts data using [Evervault Encryption](https://docs.evervault.com/developers/evervault-encryption). Evervault Strings can be used across all of our products. The encrypted data can be stored in your database as normal and can be used with any of Evervault’s other services.

```go
1encrypted := evClient.Encrypt("Hello, world!");
```

#### Parameters

- **data**Required

 The data to encrypt.

### [Decrypt](https://docs.evervault.com/sdks/go#decrypt)

---

Decrypt data previously encrypted with the `Encrypt` function or through [Relay](https://docs.evervault.com/relay). An API key with the `decrypt` permission must be used to perform this operation.

```go
1encrypted := evClient.Encrypt("Hello, world!");
2
3dataToDecrypt := make(map[string]any);
4dataToDecrypt["encryptedData"] = encrypted;
5
6decrypted := evClient.Decrypt(dataToDecrypt);
```

#### PCI Compliance

Decrypting data with our backend SDKs is not available if you are part of the PCI or HIPAA compliance use cases. Instead you can:

- Use [Relay](https://docs.evervault.com/relay) to decrypt data before it reaches third-party services.
- Use [Functions](https://docs.evervault.com/functions) or [Enclaves](https://docs.evervault.com/enclaves) to process encrypted data.

### [CreateClientSideDecryptToken](https://docs.evervault.com/sdks/go#createclientsidedecrypttoken)

---

Client Side Decrypt Tokens are versatile and short-lived tokens that frontend applications can utilise to decrypt data previously encrypted through Evervault. Client Side Decrypt Tokens are restricted to specific payloads.

By default, a Client Side Decrypt Token will live for 5 minutes into the future. The maximum time to live of the token is 10 minutes into the future.

```go
1token := evClient.CreateClientSideDecryptToken(encryptedData)
```

#### Parameters

- **payload**Required`string`

 The payload containing encrypted data that the token will be used to decrypt.

- **expiry**`time.Time`

 The time the token will expire. Defaults to 5 minutes in the future.

### [RunFunction](https://docs.evervault.com/sdks/go#runfunction)

---

Invoke an [Evervault Function](https://docs.evervault.com/functions) with a given payload.

```go
1result := evClient.RunFunction(functionName, payload)
```

#### Parameters

- **functionName**Required`string`

 The name of the function to invoke.

- **payload**Required`map[string]any`

 The payload containing encrypted data that will be passed as an argument to the Function.