# Source: https://docs.evervault.com/cards/reveal

# Card Reveal

[Pricing](https://evervault.com/pricing#encryption)

Card Reveal

[SDK](https://docs.evervault.com/sdks/javascript#uireveal)

ClientBrowser

Once you have collected encrypted cardholder data, you may need to display the plaintext card number to your users. Our Card Reveal product allows you to do this safely, without ever handling the card data in plaintext.

## [Getting started](https://docs.evervault.com/cards/reveal#getting-started)

---

The Reveal component allows you to request and display decrypted card data inside of an iframe served from our PCI-compliant infrastructure. Because the request is made from within the Evervault iframe, the plaintext card data is never exposed to your application.

### [Retrieving the encrypted card data](https://docs.evervault.com/cards/reveal#retrieving-the-encrypted-card-data)

---

To use Reveal, you will first need to have a JSON endpoint that returns the encrypted card data. It is important that this endpoint returns encrypted data, not plaintext. For example, let's say you have the following endpoint to retrieve a stored card:

```text
1// GET https://your-api.com/cards/:id
2
3{
4  "card": {
5      "number": "ev:debug:Tk9D:number:mqrANWE1KMapRVCX:A8Gse2iNxLKy8WLnBDkqtkt+TTSaJFNyc+R/toYd2d8n:FUM5vwjOIrHI+3Jk7QnVCUpHVS0aZQC80ih/wpHtR2o=:$",
6      "cvv": "ev:debug:Tk9D:number:YG1KlyImadEc/qJz:A7odbz+iMRub/WHEO9bwLI5tig+nJ12aKCfWHtMU87rJ:/g1rhC8GeaGyWbM1Y0kaT45IKw==:$",
7      "expiry": "09/28"
8    }
9  }
10}
```

It's also important that the endpoint that you create sets applicable CORS headers so that it can be accessed from the Reveal component iframe. Otherwise your requests will fail.

```
1Access-Control-Allow-Methods: POST, GET
2Access-Control-Allow-Origin: https://ui-components.evervault.com
```

Next, you need to create a new [Relay](https://docs.evervault.com/relay) for your endpoint, and configure it to decrypt the card data on response. Reveal only accepts requests made to Evervault Relay domains so you must proxy your request through a Relay.

![Reveal Relay Configuration](https://docs.evervault.com/_next/image?url=%2F_next%2Fstatic%2Fmedia%2Freveal-relay-config.05s.b9-r..a_h.png&w=3840&q=75)

#### Enforce authentication and authorization

After Relay decrypts the response, your endpoint returns the plaintext card number to the client that made the request. Evervault has no context for which of your customers can access a given card. Your backend must authenticate the request and verify that the caller is authorized to view the card before responding. Treat this endpoint with the same controls you'd apply to any other source of sensitive data.

### [Install the Evervault SDK](https://docs.evervault.com/cards/reveal#install-the-evervault-sdk)

---

Once you have an endpoint configured through Relay to retrieve the encrypted data, you can use our client side SDK to display the card data.

Our [JavaScript SDK](https://docs.evervault.com/sdks/javascript) is distributed from our CDN, and can be installed by placing this script tag in the head of your HTML file. The SDK must be loaded directly from our CDN and cannot be bundled with your application or self hosted.

```html
1<script src="https://js.evervault.com/v2"></script>
```

Once the SDK is installed, initialize it using your Team ID and App ID. You can find these in the [Evervault Dashboard](https://app.evervault.com).

```javascript
1const evervault = new Evervault("<TEAM_ID>", "<APP_ID>");
```

You can also install Evervault via the `@evervault/js` package on npm. This package is a light wrapper which handles loading the SDK from our CDN and also provides TypeScript definitions.

```javascript
1import { loadEvervault } from "@evervault/js";
2
3const evervault = loadEvervault("<TEAM_ID>", "<APP_ID>");
```

#### Frequently Asked Questions

### Why does the SDK need to be loaded from the CDN?

### How do I get my Team ID and App ID?

### Can I load the SDK asynchronously?

### [Create a Reveal component](https://docs.evervault.com/cards/reveal#create-a-reveal-component)

---

To create an instance of the Reveal component, you will need to pass in a request to your relay endpoint.

```js
1// construct a request to your relay endpoint
2const request = new Request("https://your-relay-domain.com/cards/:id", {
3  method: "GET",
4  headers: {
5    "Content-Type": "application/json",
6  },
7});
8
9const reveal = evervault.reveal(request);
```

Once you have created an instance of the Reveal component, you can use the `text` method to display data that is returned from the decrypted response. The `text` method accepts a JSON path to the field inside of the response that you want to display. Once you have created a text instance, you must mount it to the DOM using the `mount` method. This will render an iframe that displays only the field data matching the provided JSON path.

```js
1// Display text from the decrypted response card.number field
2const text = reveal.text("$.card.number", {
3format: {{
4    regex: /(.{4})/g,
5    replace: '$1 ',
6  }}
7})
8text.mount('.card')
```

Learn more about the Reveal component in the [JavaScript SDK](https://docs.evervault.com/sdks/javascript#reveal) documentation.

## [Styling](https://docs.evervault.com/cards/reveal#styling)

---

The reveal component can be fully customised to match the design of your application. This can be done by passing a `theme` option when rendering the component. A theme is just an object with a styles property. This styles property uses a CSS-as-JS format to define CSS rules for the component. These rules will be compiled to CSS and injected into the iframe.

```js
1const text = reveal.text("$.card.number", {
2  theme: {
3    styles: {
4      ":root": {
5        "color-scheme": "dark",
6      },
7      body: {
8        fontSize: 14,
9        color: "white",
10        fontFamily: "monospace",
11      },
12    },
13  },
14});
```

## [What's next](https://docs.evervault.com/cards/reveal#whats-next)

---

- [Card Collection](https://docs.evervault.com/cards/card-collection)

 Learn how to use Card Collection to collect cardholder data.

- [Network Tokens](https://docs.evervault.com/cards/network-tokens)

 Learn how to use Network Tokens to enhance your payment security.