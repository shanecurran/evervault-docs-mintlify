# Source: https://docs.evervault.com/more/faq

# FAQ

FAQ

These are some questions we are frequently asked by our customers.

## [Encryption](https://docs.evervault.com/more/faq#encryption)

---

Below you'll find questions related to encrypting data.

### [What encryption scheme does Evervault use?](https://docs.evervault.com/more/faq#what-encryption-scheme-does-evervault-use)

---

You can learn more about the Evervault Encryption Scheme (EES) [here](https://docs.evervault.com/developers/evervault-encryption).

### [Do I need to manage encryption keys?](https://docs.evervault.com/more/faq#do-i-need-to-manage-encryption-keys)

---

No. Simply include our [SDKs](https://docs.evervault.com/sdks) and Relay your data or deploy your functions to an [Evervault Function](https://docs.evervault.com/functions). We handle everything else.

### [Why is Evervault better than encryption at rest and in transit?](https://docs.evervault.com/more/faq#why-is-evervault-better-than-encryption-at-rest-and-in-transit)

---

Encryption in transit (using TLS) protects against man-in-the-middle attacks between the client and your server.

Encryption at rest (at the disk-level, file-system-level, and database-level) protects against someone taking the physical drive from your machine and overriding your file-system, and prevents a non-authenticated admin accessing your database.

However, neither encryption in transit or at rest protect against a malicious agent on your server because data still gets decrypted to be processed.

With Evervault, data never exists on your infrastructure in plaintext — so it can never be lost or leaked.

### [Why is Evervault better than open-source encryption libraries?](https://docs.evervault.com/more/faq#why-is-evervault-better-than-open-source-encryption-libraries)

---

There are two core reasons why Evervault is better than encryption libraries:

#### [1\. No plaintext data on your infrastructure](https://docs.evervault.com/more/faq#1-no-plaintext-data-on-your-infrastructure)

---

With encryption libraries like Web Crypto and Tink, you still need to decrypt sensitive data to process and get value from it. With Evervault, sensitive data is never decrypted (i.e. never exists in plaintext) on your infrastructure—so you cannot lose or leak it.

#### [2\. No need to manage encryption keys](https://docs.evervault.com/more/faq#2-no-need-to-manage-encryption-keys)

---

With encryption libraries, you still need to manage encryption keys. Using Evervault means that you do not need to manage encryption keys. We take full responsibility for key management. The way we configure key management means that Evervault cannot decrypt your data—because your app’s API key is necessary for decryption.

## [Storage](https://docs.evervault.com/more/faq#storage)

---

Below you'll find questions related to storing encrypted data.

### [Where do I store data I encrypted with Evervault?](https://docs.evervault.com/more/faq#where-do-i-store-data-i-encrypted-with-evervault)

---

You store the data in your database as normal. There’s no need to change your data structure or format.

## [Compliance](https://docs.evervault.com/more/faq#compliance)

---

### [Where can I find Evervault's compliance reports?](https://docs.evervault.com/more/faq#where-can-i-find-evervaults-compliance-reports)

---

You can request access to our PCI DSS AoC and other assurance documents from our [Trust Center](https://trust.evervault.com).

## [Roles](https://docs.evervault.com/more/faq#roles)

---

Below you'll find questions related to roles in your account.

### [What are available roles within my account?](https://docs.evervault.com/more/faq#what-are-available-roles-within-my-account)

---

In your Pro account you will see a dropdown of available roles within your team. The available roles are “Admin”, “Developer”, and “Viewer.”

Each role varies in the permissions they have for reading, creating, deleting, and updating resources within an Evervault team account.

If you are an admin of a team you can make any other member an admin or adjust their role. You can also control resource and service access by using [Scoped API Keys](https://docs.evervault.com/developers/api-keys)

#### [Admin](https://docs.evervault.com/more/faq#admin)

---

| Action | Read | Create | Update | Delete |
| --- | --- | --- | --- | --- |
| API Keys | ✅ | ✅ | ✅ | ✅ |
| Apps | ✅ | ✅ | ✅ | ✅ |
| Billing | ✅ | ❌ | ✅ | ❌ |
| Cards | ✅ | ✅ | ✅ | ✅ |
| Data roles | ✅ | ✅ | ✅ | ❌ |
| Enclaves | ✅ | ✅ | ✅ | ✅ |
| Functions | ✅ | ✅ | ✅ | ✅ |
| Invites | ✅ | ✅ | ✅ | ✅ |
| Merchants | ✅ | ✅ | ✅ | ✅ |
| Network tokens | ✅ | ✅ | ✅ | ✅ |
| Notifications | ✅ | ✅ | ✅ | ✅ |
| Relay | ✅ | ✅ | ✅ | ✅ |
| SAML connections | ✅ | ✅ | ✅ | ✅ |
| View team members | ✅ | ✅ | ✅ | ✅ |
| Teams | ✅ | ✅ | ✅ | ✅ |
| Third-party integrations | ✅ | ✅ | ✅ | ✅ |

#### [Developer](https://docs.evervault.com/more/faq#developer)

---

| Action | Read | Create | Update | Delete |
| --- | --- | --- | --- | --- |
| API Keys | ✅ | ✅ | ✅ | ✅ |
| Apps | ✅ | ✅ | ✅ | ✅ |
| Billing | ❌ | ❌ | ❌ | ❌ |
| Cards | ✅ | ✅ | ✅ | ❌ |
| Data roles | ✅ | ✅ | ✅ | ❌ |
| Enclaves | ✅ | ✅ | ✅ | ✅ |
| Functions | ✅ | ✅ | ✅ | ✅ |
| Invites | ✅ | ❌ | ❌ | ❌ |
| Merchants | ✅ | ✅ | ✅ | ❌ |
| Network tokens | ✅ | ✅ | ✅ | ❌ |
| Notifications | ✅ | ✅ | ✅ | ✅ |
| Relay | ✅ | ✅ | ✅ | ✅ |
| SAML connections | ✅ | ❌ | ❌ | ❌ |
| View team members | ✅ | ❌ | ❌ | ❌ |
| Teams | ✅ | ✅ | ❌ | ❌ |
| Third-party integrations | ✅ | ❌ | ❌ | ❌ |

#### [Viewer](https://docs.evervault.com/more/faq#viewer)

---

| Action | Read | Create | Update | Delete |
| --- | --- | --- | --- | --- |
| API Keys | ❌ | ❌ | ❌ | ❌ |
| Apps | ✅ | ❌ | ❌ | ❌ |
| Billing | ❌ | ❌ | ❌ | ❌ |
| Cards | ✅ | ❌ | ❌ | ❌ |
| Data roles | ✅ | ❌ | ❌ | ❌ |
| Enclaves | ✅ | ❌ | ❌ | ❌ |
| Functions | ✅ | ❌ | ❌ | ❌ |
| Invites | ✅ | ❌ | ❌ | ❌ |
| Merchants | ✅ | ❌ | ❌ | ❌ |
| Network tokens | ✅ | ❌ | ❌ | ❌ |
| Notifications | ✅ | ❌ | ❌ | ❌ |
| Relay | ✅ | ❌ | ❌ | ❌ |
| SAML connections | ✅ | ❌ | ❌ | ❌ |
| View team members | ✅ | ❌ | ❌ | ❌ |
| Teams | ✅ | ❌ | ❌ | ❌ |
| Third-party integrations | ✅ | ❌ | ❌ | ❌ |

## [Other](https://docs.evervault.com/more/faq#other)

---

### [Where are my Evervault API keys?](https://docs.evervault.com/more/faq#where-are-my-evervault-api-keys)

---

Your API keys can be found in [Settings](https://app.evervault.com). You can learn more on our dedicated [docs page](https://docs.evervault.com/developers/api-keys).

### [Does the Evervault API have rate limits?](https://docs.evervault.com/more/faq#does-the-evervault-api-have-rate-limits)

---

The Evervault API applies rate limits on incoming requests to safeguard stability and service reliability. Limits are enforced across these endpoints:

- [Encrypt](https://docs.evervault.com/api#encrypt)
- [Decrypt](https://docs.evervault.com/api#decrypt)
- [Functions](https://docs.evervault.com/api#createFunctionRun)
- [Fingerprint](https://docs.evervault.com/api#fingerprint)
- [BIN Lookup](https://docs.evervault.com/api#createBinLookup)
- [Real-time Account Updater Subscriptions](https://docs.evervault.com/api#createAccountUpdaterSubscription)

Requests exceeding the rate limit return a `429` status code. Rate limited requests aren't queued by Evervault, so you need to implement your own retry logic if required.

#### [Rate limits by environment](https://docs.evervault.com/more/faq#rate-limits-by-environment)

---

Rate limits are set at 100 RPM for [Sandbox apps](https://docs.evervault.com/developers/sandbox) and 6000 RPM in production. If you need higher rate limits, contact [support@evervault.com](mailto:support@evervault.com).

#### [How rate limiting works](https://docs.evervault.com/more/faq#how-rate-limiting-works)

---

Evervault uses a sliding window rate limiting model. This means requests are limited based on a rolling one minute window, rather than resetting at fixed intervals. Rate limit information is exposed in response headers on every request:

| Header | Example | Description |
| --- | --- | --- |
| `x-evervault-ratelimit` | `limit=6000, remaining=6000, reset=60` | The maximum number of requests allowed per window (`limit`), the number of requests left in the current window (`remaining`), the time (in seconds) until the window fully resets (`reset`). |
| `x-evervault-ratelimit-policy` | `6000;w=60;comment="sliding window"` | Describes the rate limit policy: maximum requests (6000), window length in seconds (w=60), and the method used. |

### [I can decrypt data in Sandbox mode but not Production. What's wrong?](https://docs.evervault.com/more/faq#i-can-decrypt-data-in-sandbox-mode-but-not-production-whats-wrong)

---

Encrypt and decrypt actions are tied to app keys. This means if you encrypt data using a sandbox app, you can't decrypt that data with your production app key. Data can only be encrypted and decrypted using the same app key.

## [Whitelisting Evervault IPs](https://docs.evervault.com/more/faq#whitelisting-evervault-ips)

---

Evervault provides a set of static IP addresses which can be used to ensure requests are originating from our infrastructure.

In the case of Relay, the request IP will always be one of the below list. Requests from Functions do not use these IPs by default, but can be configured to do so. If you're interested contact us at [support@evervault.com](mailto:support@evervault.com) to get access.

If you need to modify an allowlist to accommodate these IPs, the following static IP addresses should be whitelisted to allow requests from Evervault:

```
134.199.158.122
252.48.156.228
354.161.131.154
454.216.126.127
5168.100.164.1
6168.100.164.2
7168.100.164.3
8168.100.164.4
9168.100.164.5
10168.100.164.6
11168.100.164.7
12168.100.164.8
13168.100.164.9
14168.100.165.1
15168.100.165.2
16168.100.165.3
17168.100.165.4
18168.100.165.5
19168.100.165.6
20168.100.165.7
21168.100.165.8
22168.100.165.9
```

### [Is Evervault compliant?](https://docs.evervault.com/more/faq#is-evervault-compliant)

---

Evervault are a PCI DSS Level 1 Service Provider and SOC 2 Type II compliant. We can enter into BAAs under HIPAA. [Request our reports](mailto:compliance@evervault.com)

### [Evervault's setup guide](https://docs.evervault.com/more/faq#evervaults-setup-guide)

---

As when using any cloud based application there are always areas where both the consumer and service provider will have to manage information security responsibilities. Evervault follows the traditional SaaS model for security responsibilities. Evervault are responsible for the systems used to deliver the proposed services, and the customer is responsible for the data you chose to put through our systems & how you interact with our systems.

Securing your credentials to access our platform is a critical step in protecting your environment. We have made several options available to enhance the security of access to the platform. It is up to you to ensure these are configured. In addition to standard good security hygiene, at a minimum Evervault suggest the following security good practice when using Evervault Securely:

#### [Management plane access](https://docs.evervault.com/more/faq#management-plane-access)

---

- Implement an approval process for access and monitor account activity
- Allocate access on a least privilege basis
- Allocated credentials to individual users, do not share accounts
- Quickly Amend / Remove User Access when no longer required
- Frequently Review Access
- Store and Share Credentials and API keys Securely
- Rotate API Keys when administrator leaves
- Select robust hard to guess passwords
- Enable Multi-factor authentication
- Disable Accounts immediately if you suspect compromise and alert [support@evervault.com](mailto:support@evervault.com) for further support.
- Store your API key in a secure secrets manager application
- Configure logging and alerting to record any access to / unexpected activity involving the API key

#### [Data plane (app.evervault.com)](https://docs.evervault.com/more/faq#data-plane-appevervaultcom)

---

- Constantly review the fields that you have chosen to encrypt to ensure they are adequate
- Constantly review the chosen destination end points for your encrypted and decrypted data flows
- Implement a change and approval process to authorise changes to destinations and fields
- Adhere to Evervault patch advisories if SDKs are in use