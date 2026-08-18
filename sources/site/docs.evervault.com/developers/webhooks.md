# Source: https://docs.evervault.com/developers/webhooks

# Webhooks

Webhooks

Webhook events are notifications triggered by specific operations to which you can subscribe, allowing you to be alerted when those operations occur. These events might include scenarios such as a network token being updated, a successful 3DS session, or the completion of a function deployment. Each event is categorized by a type that defines the nature of the event, along with associated data relevant to that event.

## [Webhook Event object](https://docs.evervault.com/developers/webhooks#webhook-event-object)

---

When an event is triggered, Evervault creates a new Event object, which is sent to your Webhook Endpoint as a JSON payload. This payload includes the following fields:

- `id`: A unique identifier for the event.
- `type`: The type of event that occurred.
- `data`: Event specific data.
- `createdAt`: The timestamp when the event was created.

You can see a full list of webhook events in the [API Reference](https://docs.evervault.com/api#webhook-events).

## [Getting started](https://docs.evervault.com/developers/webhooks#getting-started)

---

To start receiving webhook events, you need to set up an API endpoint within your infrastructure that can handle POST HTTP requests and process JSON objects. This endpoint must return a 2XX HTTP status code upon successfully completing the event processing.

```javascript
1const express = require("express");
2const app = express();
3
4app.use(express.json());
5
6// Webhooks endpoint
7app.post("/evervault", (req, res) => {
8  const webhookEvent = req.body;
9
10  switch (webhookEvent.type) {
11    case "payments.network-token.updated":
12      // Process the Network Token update
13      break;
14    // Handle other event types
15    default:
16      console.log(`Unhandled event type ${event.type}`);
17  }
18
19  // Respond with HTTP status 200
20  res.status(200).send({ success: true });
21});
22
23// Start the server
24app.listen(3000, () => console.log("Running on port 3000"));
```

### [Secure your webhook endpoint](https://docs.evervault.com/developers/webhooks#secure-your-webhook-endpoint)

---

All webhook event requests are signed using a secret key, allowing you to verify that the event was sent by Evervault. Each request includes a JSON Web Token (JWT) in the `X-Evervault-Signature` header, which you can use to authenticate the request. To do this, compare the signature provided in the header with a signature you generate locally using the payload and endpoint URL.

The signature is created by generating a SHA-256 hash of the body of the request. This hash, along with the endpoint URL, is then signed using the ES256 algorithm (ECDSA with a P-256 curve) and a private key. To verify this signature, use the corresponding public key, which you can retrieve from Evervault’s JSON Web Key Set (JWKS) endpoint.

Below is an example of how to verify an Evervault webhook signature using JavaScript. For optimal performance, it’s recommended to cache the JWKS instead of fetching it with each request.

```javascript
1const { createRemoteJWKSet, jwtVerify } = require("jose");
2const crypto = require("crypto");
3
4// Function to verify Evervault webhook
5async function verifyWebhook(req) {
6  try {
7    // Convert the request body to a JSON string
8    const jsonStr = JSON.stringify(req.body);
9
10    // Retrieve the JWT signature from the request headers
11    const jwt = req.headers["X-Evervault-Signature"];
12
13    // Reconstruct the SHA-256 hash of the request body
14    const reconstructedBodySha256 = crypto
15      .createHash("sha256")
16      .update(jsonStr)
17      .digest("base64");
18
19    // Reconstruct the full endpoint URL
20    const reconstructedEndpointUrl = `${req.protocol}://${req.get("host")}${
21      req.originalUrl
22    }`;
23
24    // Fetch the JWKS (JSON Web Key Set) for webhook verification
25    const JWKS = createRemoteJWKSet(
26      new URL("https://api.evervault.com/jwks/webhooks.json")
27    );
28
29    // Verify the JWT using the JWKS
30    const { payload } = await jwtVerify(jwt, JWKS);
31    const { bodySha256, endpointUrl } = payload;
32
33    // Validate the reconstructed body hash and endpoint URL against the JWT payload
34    if (
35      reconstructedBodySha256 !== bodySha256 ||
36      reconstructedEndpointUrl !== endpointUrl
37    ) {
38      throw new Error("Body or endpoint URL could not be verified");
39    } else {
40      console.log("Webhook verified!");
41    }
42  } catch (error) {
43    console.error("Webhook verification failed.", error);
44    throw error;
45  }
46}
47
48// Example usage of the verifyWebhook function
49await verifyWebhook(req);
```

### [Register your webhook endpoint](https://docs.evervault.com/developers/webhooks#register-your-webhook-endpoint)

---

After deploying your new endpoint, you can register it as a webhook endpoint with Evervault through either the [Dashboard](https://app.evervault.com) (**Settings > Webhooks**) or the [Evervault API](https://docs.evervault.com/api). You’ll need to subscribe this endpoint to the specific events you wish to receive. Once subscribed, Evervault will send those events to the registered endpoint whenever they occur for your app.

## [Webhook event delivery](https://docs.evervault.com/developers/webhooks#webhook-event-delivery)

---

Webhook events are delivered to a webhook endpoint via a POST request over HTTPS. The request includes a `Content-Type` header set to `application/json`. A webhook event is deemed successfully delivered when the Webhook Endpoint responds with a 2XX HTTP status code.

Single delivery is not guaranteed, and in rare cases, a eebhook event may be delivered more than once. To handle potential duplicates, you can use the `id` field in the event payload to identify and filter out duplicate events.

You can register a webhook endpoint either through the [Evervault dashboard](https://app.evervault.com) or via the [Evervault API](https://docs.evervault.com/api). An Evervault app can have multiple webhook endpoints registered, with each endpoint subscribed to a specific set of events.

### [Retries](https://docs.evervault.com/developers/webhooks#retries)

---

If the webhook endpoint does not respond with a 2XX status code, Evervault will automatically retry sending the event using an exponential backoff strategy, gradually increasing the delay between each retry. This process continues until the event is successfully delivered or until 5 days (120 hours) have passed. If the event cannot be delivered within this timeframe, it will be permanently discarded.

### [Monitoring](https://docs.evervault.com/developers/webhooks#monitoring)

---

You can monitor Webhook Event deliveries through the [Evervault Dashboard](https://app.evervault.com), under the Logs tab. The logs include detailed information about each event, such as timestamps and status codes, enabling you to quickly diagnose and address delivery issues.