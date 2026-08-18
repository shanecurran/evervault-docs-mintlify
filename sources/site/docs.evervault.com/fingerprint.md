# Source: https://docs.evervault.com/fingerprint

# Fingerprint

[Pricing](https://evervault.com/pricing#encryption) [Sandbox support](https://docs.evervault.com/developers/sandbox)

Fingerprint

Use the [Fingerprint API](https://docs.evervault.com/api#fingerprint) to retrieve metadata about any encrypted value. For example, if you pass an encrypted card, you can retrieve the card brand, the last four digits, etc.

```javascript
1const response = await fetch("https://api.evervault.com/fingerprint", {
2  method: "POST",
3  headers: {
4    "Content-Type": "application/json",
5    Authorization: "Basic " + btoa("<app_id>:<api_key>"),
6  },
7  body: JSON.stringify({
8    token:
9      "ev:debug:Tk9D:HBpzdbFWXbX/N2cC:AyjMY/SKO49SlkXcDPtCGs+DxnUn/F8/lAtajCYZ/xT7:KV7AUn9vJJkZDtL8PKdOc8Y11yTL2vZQasFuHqM=:$",
10  }),
11});
```

The API responds with an object containing details about the encrypted data, as well as the card metadata inside of the `metadata` field.

```json
1{
2  "type": "string",
3  "category": "card-number",
4  "encryptedAt": 1700067122000,
5  "role": null,
6  "fingerprint": "u0ljSwrqhhUv7GykyCHB/A2bgVGXq06fnG9bOI27Sbg/tAOz3myr5zsfbasEWuMLiH6jZayu3AHGfiB7l+Bbjg",
7  "metadata": {
8    "bin": "424242",
9    "lastFour": "4242",
10    "brand": "visa",
11    "funding": "debit",
12    "segment": "consumer",
13    "country": "gb",
14    "currency": "gbp",
15    "issuer": "Gringotts Wizarding Bank and Trust Company"
16  }
17}
```

## [BIN Lookup vs. Fingerprint](https://docs.evervault.com/fingerprint#bin-lookup-vs-fingerprint)

---

| Metadata | Description | Fingerprint | BIN Lookup |
| --- | --- | --- | --- |
| Fingerprint | A unique identifier for the encrypted card. This can be used to detect card reuse. | | |
| BIN | The first 6 or 8 digits of the card number. | | |
| Last 4 | The last 4 digits of the card number. | | |
| Brand | The card brand, such as Visa or Mastercard. | | |
| Funding | The card funding type specifies the method by which transactions are financed (e.g. debit, credit). | | |
| Segment | The card segment indicates the primary market or usage category of the card (e.g. consumer, etc.). | | |
| Country | The country where the card was issued. | | |
| Currency | The currency of the card. | | |
| Issuer | The name of the card issuer. | | |
| Product Name | The name of the card product. | | |
| Fast Funds | Indicates whether the card supports fast funds (e.g. domestic, cross-border). | | |
| Match Precision | Indicates how many leading digits of the submitted BIN are confirmed by the matched data. A higher value means a more specific match. When multiple matches are found, the value represents the least precise BIN range the submitted BIN could belong to. | | |
| Three DS | Details on supported 3D Secure versions and ACS indicators for the card range. | | |

See [BIN Lookup](https://docs.evervault.com/cards/insights-and-verification#bin-lookup) for retrieving metadata for a BIN range instead of a single encrypted card.

## [What's next](https://docs.evervault.com/fingerprint#whats-next)

---

- [Relay](https://docs.evervault.com/relay)

 Learn how to use Relay to encrypt or decrypt data in transit, without changing your application code.

- [Functions](https://docs.evervault.com/functions)

 Learn how to use Functions to process encrypted data with your own code.