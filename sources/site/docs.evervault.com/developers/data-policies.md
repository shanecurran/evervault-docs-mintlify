# Source: https://docs.evervault.com/developers/data-policies

# Data policies

Data policies

Data policies are rules that govern the conditions under which specific pieces of encrypted data can be decrypted. These policies are fine-grained and can be created to explicitly permit or forbid decryption, depending on the context of the decryption. These policies are embedded in the encrypted data at the time of encryption, ensuring that the data itself understands where and when it can be decrypted.

Here are some examples of what data policies can be used for:

- Permit decryption of OAuth tokens using Relay to a specific destination
- Permit decryption of data by a given Evervault Function
- Permit decryption of data by an IP address
- Permit decryption for a specific amount of time
- Permit decryption for a specific revision of an Enclave using PCRs

## [Data roles](https://docs.evervault.com/developers/data-policies#data-roles)

---

Data roles are an abstraction for a category of data. They can be attached to a piece of data at encryption time, allowing for granular control over how that data can be decrypted in the future. Each data role has a corresponding set of decryption policies that specify how data tagged with that role can be decrypted. These policies are evaluated at decryption time and determine whether or not a particular piece of data can be decrypted given the current context.

Data roles can be managed in the Evervault Dashboard through the **Data Policies** section. Roles must be created in the dashboard before they can be associated with individual data elements.

### [Assign policies to a role](https://docs.evervault.com/developers/data-policies#assign-policies-to-a-role)

---

Data policies are attached to specific roles and can be managed via the Evervault Dashboard. In contrast to data roles, which become fixed once embedded in encrypted data, policies remain changeable. This flexibility accommodates the evolution of data usage scenarios over time, allowing for adaptations that may differ from initial use cases.

### [Attaching a role to a piece of data](https://docs.evervault.com/developers/data-policies#attaching-a-role-to-a-piece-of-data)

---

A data role is attached to data during the encryption process. The data role is embedded into the encrypted data along with important metadata. Attaching a data role to data can be done in a few different ways based on how you’re using Evervault to encrypt your data.

#### [Attaching roles using Relay](https://docs.evervault.com/developers/data-policies#attaching-roles-using-relay)

---

A data role can be assigned to values encrypted using Relay. A data role can be specified when adding a field to encrypt to your Relay configuration.

[Learn more about how to encrypt data with Relay](https://docs.evervault.com/relay)

#### [Attaching roles using the Encrypt API](https://docs.evervault.com/developers/data-policies#attaching-roles-using-the-encrypt-api)

---

A data role can be provided when encrypting a value using the Encrypt API. The data role slug can be provided using the `X-Evervault-Data-Role` header.

```bash
1curl https://api.evervault.com/encrypt -u <app_id>:<api_key>
2	-H 'X-Evervault-Data-Role: <data_role_slug>'
3	-H 'Content-Type: application/json'
4	-d '"Hello World!"'
```

[Learn more in the API reference](https://docs.evervault.com/api#encrypt).

#### [Attaching roles in an Enclave](https://docs.evervault.com/developers/data-policies#attaching-roles-in-an-enclave)

---

A data role can be provided when encrypting a value using the Encrypt endpoint within your Enclave. The data role slug can be provided using the `X-Evervault-Data-Role` header.

```bash
1curl http://127.0.0.1:9999/encrypt
2	-H 'X-Evervault-Data-Role: <data_role_slug>'
3	-H 'Content-Type: application/json'
4	-d '"Hello World!"'
```

[Learn more about encrypting data in an Enclave](https://docs.evervault.com/enclaves#encrypt).

#### [Attaching roles using the SDK](https://docs.evervault.com/developers/data-policies#attaching-roles-using-the-sdk)

---

A data role can be provided when encrypting a value using one of Evervault’s SDKs. The data role slug can be passed as an argument to the `encrypt` function.

```javascript
1const evervault = new Evervault("<APP_ID>", "<API_KEY>");
2evervault.encrypt("Hello World!", "<data_role_slug>");
```

[Learn more in the SDK references](https://docs.evervault.com/sdks).

## [Policies evaluation](https://docs.evervault.com/developers/data-policies#policies-evaluation)

---

When decrypting data linked to a specific role, the associated policies for that role are retrieved. These policies are assessed in the following manner:

1. The policies are individually examined, and decryption is immediately rejected if any policy contains a rule that explicitly prohibits it.
2. In the absence of any explicit denial, the presence of at least one policy that explicitly authorizes decryption will result in decryption being permitted. Without such explicit permission, decryption is not allowed.