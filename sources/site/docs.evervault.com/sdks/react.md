# Source: https://docs.evervault.com/sdks/react

# React

React

[GitHub](https://github.com/evervault/evervault-js/tree/master/packages/react) [NPM](https://www.npmjs.com/package/@evervault/react)

## [Getting Started](https://docs.evervault.com/sdks/react#getting-started)

---

Our React SDK is distributed via npm and can be installed using your preferred package manager.

npmyarnpnpm

```bash
1npm install @evervault/react
```

Once installed, Initialize the SDK by wrapping your application with the `EvervaultProvider` component.

```jsx
1import { EvervaultProvider } from "@evervault/react";
2
3export default function App() {
4  return (
5    <EvervaultProvider teamId="<TEAM_ID>" appId="<APP_ID>">
6      ...
7    </EvervaultProvider>
8  );
9}
```

## [Encrypting Data](https://docs.evervault.com/sdks/react#encrypting-data)

---

Once you've added the `<EvervaultProvider>`, you can access the `useEvervault()` hook in its children. The `useEvervault()` hook returns an initialized instance of the [JavaScript SDK](https://docs.evervault.com/sdks/javascript), which includes the `encrypt()` function. The `encrypt()` function can be used to encrypt plaintext data in your application.

```jsx
1import { useState } from "react";
2import { useEvervault } from "@evervault/react";
3
4export default function ChildComponent() {
5  const evervault = useEvervault();
6  const [message, setMessage] = useState("");
7
8  const handleSubmit = async (e) => {
9    e.preventDefault();
10    const encryptedMessage = await evervault.encrypt(message);
11    alert(encryptedMessage);
12  };
13
14  return (
15    <form onSubmit={handleSubmit}>
16      <input value={message} onChange={(e) => setMessage(e.target.value)} />
17      <button>Submit</button>
18    </form>
19  );
20}
```

## [Components](https://docs.evervault.com/sdks/react#components)

---

### [EvervaultProvider](https://docs.evervault.com/sdks/react#evervaultprovider)

---

Sets up a client for interacting with Evervault. You must provide a `teamId` and `appId` to the provider.

```jsx
1<EvervaultProvider teamId={String} appId={String}>
2  {children}
3</EvervaultProvider>
```

#### Props

- **teamId**Required`String`

 The unique identifier for your Team.

- **appId**Required`String`

 The unique identifier for your App.

- **onLoadError**`(error: unknown) => void`

 A callback function that is called if the SDK fails to load. Use the [isScriptLoadError](https://docs.evervault.com/sdks/react#isscriptloaderror) utility to determine the cause of the error.

- **loadTimeout**`Number`

 The timeout in milliseconds for the SDK to load. Defaults to `15000` (15s).

The `EvervaultProvider` accepts a `ref` that exposes a `reload()` method that you can use to reload the script if it fails.

#### Ref Methods

- **reload**`() => void`

 Attempts to reload the Evervault script. Typically called in response to an `onLoadError` event.

### [Card](https://docs.evervault.com/sdks/react#card)

---

The Card Component allows you to collect and encrypt card data in a completely PCI-compliant environment. See [Card Collection](https://docs.evervault.com/cards/card-collection) for more information.

```jsx
1import { Card, themes } from "@evervault/react";
2const theme = themes.clean();
3
4export function Checkout() {
5  const handleChange = (details) => {
6    console.log(details);
7  };
8
9  return (
10    <div>
11      <Card theme={theme} onChange={handleChange} />
12    </div>
13  );
14}
```

#### Props

- **theme**`Object`

 The theme to use for the Card. See the [styling section](https://docs.evervault.com/cards/card-collection#styling) for more information.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **icons**`Boolean | Record<brand, string>`

 If set to true, the component will display icons for the detected card brand. You can customize icons by passing an object with the brand as the key and src URL as the value.

- **autoFocus**`Boolean`

 If set to true, the component will automatically focus the first field when the component is mounted.

- **autoProgress**`Boolean`

 If set to true, the component automatically moves focus to the next field when the current field is complete.

- **autoComplete**`Object`

 Controls browser autocomplete behavior per field.

 Show properties

 - **autoComplete.name**`Boolean`

 Enable browser autocomplete for the name field.

 - **autoComplete.number**`Boolean`

 Enable browser autocomplete for the card number field.

 - **autoComplete.expiry**`Boolean`

 Enable browser autocomplete for the expiry field.

 - **autoComplete.cvc**`Boolean`

 Enable browser autocomplete for the CVC field.

- **acceptedBrands**`string[]`

 Restricts the component to only accept the specified card brands. If not provided, all brands are accepted. Possible values are `visa`, `mastercard`, `american-express`, `diners-club`, `discover`, `jcb`, `unionpay`, `maestro`, `elo`, `mir`, `hiper`, `hipercard`, `szep`, `uatp`, `rupay`. Custom brands defined using `customBrands` are accepted regardless of this list.

- **customBrands**`CustomBrand[]`

 An array of custom card brand definitions. Use `evervault.brands.create` from the browser SDK to create them. Custom brands are always accepted, even when `acceptedBrands` is set. See the [custom card brands](https://docs.evervault.com/cards/card-collection?client=react#custom-card-brands) section for usage examples.

- **fields**`String[]`

 Allows you to configure the fields displayed in the component. Possible values are `name`, `number`, `expiry`, and `cvc`. By default only number, expiry and cvc will be shown.

- **defaultValues**`Object`

 Sets default values for card fields on mount.

 Show properties

 - **defaultValues.name**`String`

 Default value for the cardholder name field.

- **redactCVC**`Boolean`

 Sets the `type` attribute of the CVC field to `password` in order to visually redact the CVC field..

- **allow3DigitAmexCVC**`Boolean`

 If set to false, rejects 3-digit CVCs for American Express cards and requires a 4-digit CVC. Defaults to `true`.

- **translations**`Object`

 Allows you to customize the translations of the component.

 Show properties

 - **translations.name.label**

 Customize the label for the name field.

 - **translations.name.placeholder**

 Customize the placeholder for the name field.

 - **translations.name.errors.invalid**

 Customize the error message for the name field when the value is invalid.

 - **translations.number.label**

 Customize the label for the number field.

 - **translations.number.placeholder**

 Customize the placeholder for the number field.

 - **translations.number.errors.invalid**

 Customize the error message for the number field when the value is invalid.

 - **translations.expiry.label**

 Customize the label for the expiry field.

 - **translations.expiry.placeholder**

 Customize the placeholder for the expiry field.

 - **translations.expiry.errors.invalid**

 Customize the error message for the expiry field when the value is invalid.

 - **translations.cvc.label**

 Customize the label for the cvc field.

 - **translations.cvc.placeholder**

 Customize the placeholder for the cvc field.

 - **translations.cvc.errors.invalid**

 Customize the error message for the cvc field when the value is invalid.

- **validation**`Object`

 Allows you to customize the validation logic of the component.

 Show properties

 - **validation.name.regex**`RegExp`

 A regex pattern that the name must match in order to be considered valid. You can use this option to only allow certain characters.

 - **validation.cvc.optional**`Boolean`

 When set to `true`, the CVC field is treated as optional. The card is considered valid even if no CVC is entered. If a CVC is entered, it is validated as normal. Defaults to `false`.

- **onChange**`(payload: Object) => void`

 Triggered whenever the component's state is updated.

 Show Payload

 - **card.name**`String`

 The card holder name.

 - **card.number**`String`

 The encrypted card number. This will only be present if the number is valid.

 - **card.brand**`String`

 The brand that issued the card.

 - **card.lastFour**`String`

 The last 4 digits of the card. This will only be present if the number is valid.

 - **card.bin**`String`

 The bin for the card. This will only be present if the number id valid.

 - **card.expiry.month**`String`

 The month for the card expiry field.

 - **card.expiry.year**`String`

 The year for the card expiry field.

 - **card.cvc**`String`

 The encrypted card CVC.

 - **card.errors**`Object`

 Validation errors related to the card details.

 - **card.isValid**`Boolean`

 Whether or not there are any errors shown in the component.

 - **card.isComplete**`Boolean`

 Whether or not all of the fields have been filled out successfully with valid values.

- **onComplete**`(payload: Object) => void`

 Triggered when the component is complete.

 Show Payload

 - **card.name**`String`

 The card holder name.

 - **card.number**`String`

 The encrypted card number. This will only be present if the number is valid.

 - **card.brand**`String`

 The brand that issued the card.

 - **card.lastFour**`String`

 The last 4 digits of the card. This will only be present if the number is valid.

 - **card.bin**`String`

 The bin for the card. This will only be present if the number id valid.

 - **card.expiry.month**`String`

 The month for the card expiry field.

 - **card.expiry.year**`String`

 The year for the card expiry field.

 - **card.cvc**`String`

 The encrypted card CVC.

 - **card.errors**`Object`

 Validation errors related to the card details.

 - **card.isValid**`Boolean`

 Whether or not there are any errors shown in the component.

 - **card.isComplete**`Boolean`

 Whether or not all of the fields have been filled out successfully with valid values.

- **onValidate**`(payload: Object) => void`

 Triggered when the component is programmatically validated with the `validate()` ref method.

 Show Payload

 - **card.name**`String`

 The card holder name.

 - **card.number**`String`

 The encrypted card number. This will only be present if the number is valid.

 - **card.brand**`String`

 The brand that issued the card.

 - **card.lastFour**`String`

 The last 4 digits of the card. This will only be present if the number is valid.

 - **card.bin**`String`

 The bin for the card. This will only be present if the number id valid.

 - **card.expiry.month**`String`

 The month for the card expiry field.

 - **card.expiry.year**`String`

 The year for the card expiry field.

 - **card.cvc**`String`

 The encrypted card CVC.

 - **card.errors**`Object`

 Validation errors related to the card details.

 - **card.isValid**`Boolean`

 Whether or not there are any errors shown in the component.

 - **card.isComplete**`Boolean`

 Whether or not all of the fields have been filled out successfully with valid values.

- **onSwipe**`(payload: Object) => void`

 Triggered when the component is swiped.

 Show properties

 - **brand**`String`

 The brand that issued the card.

 - **localBrands**`String[]`

 The brands that are supported by the component.

 - **number**`String`

 The card number.

 - **expiry**`Object`

 The expiry date of the card.

 - **firstName**`String`

 The first name of the card holder.

 - **lastName**`String`

 The last name of the card holder.

 - **lastFour**`String`

 The last 4 digits of the card.

 - **bin**`String`

 The bin for the card.

- **onFocus**`(event: { field: string, data: Object }) => void`

 Triggered when a card field receives focus. The `field` property identifies which field received focus (`name`, `number`, `expiry`, or `cvc`).

- **onBlur**`(event: { field: string, data: Object }) => void`

 Triggered when a card field loses focus. The `field` property identifies which field lost focus (`name`, `number`, `expiry`, or `cvc`).

- **onKeyUp**`(event: { field: string, data: Object }) => void`

 Triggered on a key-up event within a card field. The `field` property identifies the active field.

- **onKeyDown**`(event: { field: string, data: Object }) => void`

 Triggered on a key-down event within a card field. The `field` property identifies the active field.

- **onReady**`() => void`

 Triggered when the component has loaded and is ready to be used.

- **onError**`() => void`

 Triggered when the component encounters an error and fails to load.

The `Card` component accepts a `ref` that exposes the following methods:

#### Ref methods

- **validate**`() => void`

 Programmatically triggers validation on all card fields and emits a `validate` event with the current payload. Use this with the `onValidate` callback to implement submit-time validation.

### [ThreeDSecure](https://docs.evervault.com/sdks/react#threedsecure)

---

The ThreeDSecure component can be used instead of the [useThreeDSecure](https://docs.evervault.com/sdks/react#useThreeDSecure) hook when you want more control over how and where the 3D Secure iframe is displayed. In order to use the component you must first [create a 3D Secure session](https://docs.evervault.com/api#createThreeDSSession) on your backend.

```jsx
1import { ThreeDSecure } from "@evervault/react";
2
3export function MyComponent() {
4  const handleSuccess = () => {
5    console.log("3D Secure authentication complete");
6  };
7
8  return (
9    <ThreeDSecure session="tds_visa_123456789" onSuccess={handleSuccess} />
10  );
11}
```

#### Props

- **session**Required`String`

 The 3D Secure session ID. A 3D Secure session can be created using the [API](https://docs.evervault.com/api#createThreeDSSession).

- **theme**`Object`

 Allows you to customize the appearance of the component. Note: You can't customize the appearance of the iframe content itself. This is controlled by the card issuer.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **size**`{ width: string, height: string }`

 This size of the 3D Secure iframe. Card issuers are required to support content at 250x400, 390x400, 500x600, 600x400. The default size is 500x600.

- **failOnChallenge**`Boolean | () => Boolean | () => Promise<Boolean>`

 If set to true, the component will fail 3DS authentication when a challenge is requested and no challenge will be shown. Alternatively, you can provide a function which will be called when a challenge is requested. If the function returns true 3DS authentication will fail, if it returns false the challenge will be shown.

- **onSuccess**`Function`

 The 'success' event will be fired once the 3D Secure authentication process has been completed successfully. You should use this event to trigger your backend to finalize the payment. Your backend can use the [Retrieve 3DS Session](https://docs.evervault.com/api#retrieveThreeDSSession) endpoint to retrieve the cryptogram for the session and complete the payment.

- **onFailure**`Function`

 The 'failure' event will be fired if the 3D Secure authentication process fails. You should use this event to handle the failure and inform the user and prompt them to try again.

- **onError**`Function`

 The error event will be fired if the component fails to load.

- **onReady**`Function`

 The ready event will be fired once the component has fully loaded and is ready to be displayed. This is often used to show a loading state while the component loads.

### [Reveal](https://docs.evervault.com/sdks/react#reveal)

---

The Reveal component allows you to display previously encrypted card data to your users in plaintext in a secure iframe hosted by Evervault. See [Card Reveal](https://docs.evervault.com/cards/reveal) for more information.

```jsx
1import { useMemo } from "react";
2import { Reveal } from "@evervault/react";
3
4export function MyComponent() {
5  const request = useMemo(() => {
6    return new Request("<YOUR_ENDPOINT>");
7  }, []);
8
9  return (
10    <Reveal request={request}>
11      <Reveal.Text path="$.card.number" />
12      <Reveal.CopyButton path="$.card.number" text="Copy Number" />
13    </Reveal>
14  );
15}
```

#### Props

- **request**Required`Request`

 The request to use to fetch the encrypted data.

- **onReady**`Function`

 Triggered when the component has fully loaded and is ready to be shown.

- **onError**`Function`

 Triggered when the component fails to load.

### [Reveal.Text](https://docs.evervault.com/sdks/react#revealtext)

---

Creates a Reveal Text consumer component. The Reveal Text consumer allows you to render a selected field from the request response. This component must be rendered as a child of the Reveal component.

```jsx
1import { useMemo } from "react";
2import { Reveal } from "@evervault/react";
3
4export function MyComponent() {
5  const request = useMemo(() => {
6    return new Request("<YOUR_ENDPOINT>");
7  }, []);
8
9  return (
10    <Reveal request={request}>
11      <Reveal.Text path="$.user.pin" />
12    </Reveal>
13  );
14}
```

#### Props

- **theme**`Object`

 Allows you to completely customize the appearance of the component.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **path**Required`String`

 A [JSON path](https://jsonpath.com/) selector for the response field you want to display.

- **format**`Object`

 Allows you to use regex matching to format the field value.

 Show properties

 - **regex**`String`

 The regex statement to match against the value.

 - **replace**`String`

 The text to replace the value with. You can use $ to reference matched regex groups.

### [Reveal.CopyButton](https://docs.evervault.com/sdks/react#revealcopybutton)

---

Creates a Reveal Copy Button consumer component. This renders a button which when clicked will copy a response field to the users clipboard. This component must be rendered as a child of the Reveal component.

```jsx
1import { useMemo } from "react";
2import { Reveal } from "@evervault/react";
3
4export function MyComponent() {
5  const request = useMemo(() => {
6    return new Request("<YOUR_ENDPOINT>");
7  }, []);
8
9  return (
10    <Reveal request={request}>
11      <Reveal.CopyButton path="$.card.number" />
12    </Reveal>
13  );
14}
```

#### Props

- **path**Required`String`

 A [JSON path](https://jsonpath.com/) selector for the response field you want to copy.

- **theme**`Object`

 Allows you to completely customize the appearance of the component.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **format**`Object`

 Allows you to use regex matching to format the field value.

 Show properties

 - **regex**`String`

 The regex statement to match against the value.

 - **replace**`String`

 The text to replace the value with. You can use $ to reference matched regex groups.

- **onCopy**`() => void`

 A callback function that is called when the button is clicked.

### [Pin](https://docs.evervault.com/sdks/react#pin)

---

Creates a Pin component which allows you to collect and encrypt pin numbers in a completely PCI-compliant environment.

```jsx
1import { Pin, themes } from "@evervault/react";
2const theme = themes.clean();
3
4export function MyComponent() {
5  const handleChange = (details) => {
6    console.log(details);
7  };
8
9  return (
10    <div>
11      <Pin theme={theme} onChange={handleChange} />
12    </div>
13  );
14}
```

#### Props

- **theme**`Object`

 The theme to use for the Pin.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **autoFocus**`Boolean`

 If set to true, the component will automatically steal focus when it mounts.

- **length**`Number`

 Change the length of the pin number.

- **mode**`numeric | alphanumeric`

 If set to 'alphanumeric' the pin number will also accept letters as input.

- **inputType**`"number" | "text" | "password"`

 Sets the `type` attribute of the underlying input elements used to capture the pin. Defaults to `"number"`.

- **onChange**`(payload: Object) => void`

 Triggered whenever the component's state is updated.

 Show Payload

 - **value**`String`

 The encrypted pin number.

 - **isComplete**`Boolean`

 Whether or not the pin number field is complete.

- **onComplete**`(payload: Object) => void`

 Triggered when the pin number field has been fully filled out by the user.

 Show Payload

 - **value**`String`

 The encrypted pin number.

 - **isCompleteBoolean**`Boolean`

 Whether or not the pin number field is complete.

- **onReady**`Function`

 Triggered when the component has fully loaded and is ready to be shown.

- **onError**`Function`

 Triggered when the component fails to load. If you want to respond to validation errors you should use the change event instead.

## [Hooks](https://docs.evervault.com/sdks/react#hooks)

---

### [useEvervault](https://docs.evervault.com/sdks/react#useevervault)

---

The `useEvervault` hook is accessible in children of the EvervaultProvider, and returns an initialized instance of the Evervault [JavaScript SDK](https://docs.evervault.com/sdks/javascript). One of the functions included in the returned object is `encrypt()`, which can be passed any plaintext data structure.

```jsx
1const evervault = useEvervault();
```

#### [.encrypt()](https://docs.evervault.com/sdks/react#encrypt)

---

Encrypts data using Evervault Encryption. Evervault Strings can be used across all of our products. It is accessible on the returned value from the `useEvervault()` hook. To encrypt data using the React.js SDK, simply pass a String or an Object into the `evervault.encrypt()` function.

The encrypted data can be passed to your server and stored in your database as normal. It can also be used with any of Evervault's other services.

```jsx
1function MyComponent() {
2  const evervault = useEvervault();
3
4  const handleEncrypt = async () => {
5    const encrypted = await evervault.encrypt("Hello, world!");
6    console.log(encrypted);
7  };
8
9  return <button onClick={handleEncrypt}>Encrypt</button>;
10}
```

#### Parameters

- **data**Required`String | Object | Array | File | Blob`

 The data to encrypt.

#### [.decrypt()](https://docs.evervault.com/sdks/react#decrypt)

---

Allows you to decrypt a previously encrypted piece of data using a client side token. The token is a time bound token for decrypting data. The token can be generated using our [backend SDKs](https://docs.evervault.com/sdks) or through our [REST API](https://docs.evervault.com/api).

The payload must be the same payload that was used to create the token and expires in a maximum of 10 minutes depending on the expiry set when creating the token.

The payload can be any `String` or `Object` and it will be returned, decrypted, in the same form.

```jsx
1const evervault = useEvervault();
2const data = await evervault.encrypt("Hello, world!");
3const decrypted = await evervault.decrypt("[client-side-token]", data);
```

#### Parameters

- **token**Required`String`

 A valid [client-side token](https://docs.evervault.com/api#client-side-tokens) with permissions to decrypt the data.

- **data**Required`String | Object`

 The encrypted data to decrypt.

#### [.brands.create()](https://docs.evervault.com/sdks/react#brandscreate)

---

Creates a custom card brand definition that can be passed to the `customBrands` prop on [`Card`](https://docs.evervault.com/sdks/react#card). Use this to add support for card networks that aren't included in Evervault's built-in brand list.

```javascript
1const acmeBrand = evervault.brands.create("acme-card", {
2  numberValidationRules: {
3    ranges: [9900, [88000, 88999]],
4    lengths: [16],
5  },
6  securityCodeValidationRules: {
7    lengths: [3],
8  },
9})
```

#### Parameters

- **name**Required`string`

 A unique identifier for the brand. This value is returned in the `localBrands` array of the card change payload.

- **options**Required`Object`

 Configuration for the custom brand.

 Show properties

 - **options.numberValidationRules**Required`Object`

 Rules used to validate card numbers for this brand.

 Show properties

 - **options.numberValidationRules.ranges**Required`Array<number | [number, number]>`

 Bank identification number (BIN) prefixes or ranges that identify cards belonging to this brand. A single number matches cards starting with that prefix (e.g., `9900`). A two-element tuple defines an inclusive range of BIN prefixes (e.g., `[88000, 88999]`).

 - **options.numberValidationRules.lengths**Required`number[]`

 The valid card number lengths for this brand.

 - **options.numberValidationRules.luhnCheck**`Boolean`

 Whether to validate the card number using the Luhn algorithm. Defaults to `true`.

 - **options.securityCodeValidationRules**Required`Object`

 Rules used to validate the CVC for this brand.

 Show properties

 - **options.securityCodeValidationRules.lengths**Required`Array<3 | 4>`

 The valid CVC lengths for this brand. Accepts 3, 4 or both.

 - **options.iconSrc**`string`

 A URL for the brand's icon. Displayed in the card component when a matching card number is entered.

### [useThreeDSecure](https://docs.evervault.com/sdks/react#usethreedsecure)

---

The useThreeDSecure hook can be used in combination with the Evervault API to perform 3D Secure authentication. In order to use the hook you must first [create a 3D Secure session](https://docs.evervault.com/api#createThreeDSSession) on your backend and pass it to your frontend. The hook will manage displaying the 3D Secure iframe inside of a modal window and handle the authentication process.

Note: If you want more control over how and where the 3D Secure iframe is displayed you can use the [ThreeDSecure](https://docs.evervault.com/sdks/react#three-d-secure) component instead.

See [3D Secure](https://docs.evervault.com/cards/3d-secure) for more information.

```jsx
1import { Card, useThreeDSecure } from "@evervault/react";
2import { createThreeDSSession, finalizePayment } from "./api";
3
4function Checkout() {
5  const threeDSecure = useThreeDSecure();
6
7  const handlePay = async () => {
8    const session = await createThreeDSSession();
9    threeDSecure.start(session, {
10      onSuccess: () => {
11        finalizePayment(session);
12      },
13    });
14  };
15
16  return (
17    <>
18      <Card />
19      <button onClick={handlePay}>Pay</button>
20    </>
21  );
22}
```

#### Options

- **theme**`Object`

 Allows you to customize the appearance of the component. Note: You can't customize the appearance of the iframe content itself. This is controlled by the card issuer.

- **colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **size**`{ width: string, height: string }`

 This size of the 3D Secure iframe. Card issuers are required to support content at 250x400, 390x400, 500x600, 600x400. The default size is 500x600.

- **failOnChallenge**`Boolean | () => Boolean | () => Promise<Boolean>`

 If set to true, the component will fail 3DS authentication when a challenge is requested and no challenge will be shown. Alternatively, you can provide a function which will be called when a challenge is requested. If the function returns true 3DS authentication will fail, if it returns false the challenge will be shown.

#### [threeDSecure.start()](https://docs.evervault.com/sdks/react#threedsecurestart)

---

The start function is used to begin the 3D Secure authentication process.

#### Parameters

- **session**Required`String`

 The 3D Secure session ID. A 3D Secure session can be created using the [API](https://docs.evervault.com/api#createThreeDSSession).

- **options.onSuccess**`Function`

 The 'success' event will be fired once the 3D Secure authentication process has been completed successfully. You should use this event to trigger your backend to finalize the payment. Your backend can use the [Retrieve 3DS Session](https://docs.evervault.com/api#retrieveThreeDSSession) endpoint to retrieve the cryptogram for the session and complete the payment.

- **options.onFailure**`Function`

 The 'failure' event will be fired if the 3D Secure authentication process fails. You should use this event to handle the failure and inform the user and prompt them to try again.

- **options.onError**`Function`

 The error event will be fired if the component fails to load.

- **options.onReady**`Function`

 The ready event will be fired once the component has fully loaded and is ready to be displayed. This is often used to show a loading state while the component loads.

#### [threeDSecure.update()](https://docs.evervault.com/sdks/react#threedsecureupdate)

---

The update function updates the options passed to the active 3D Secure instance without restarting the authentication flow.

#### Parameters

- **options.theme**`Object`

 Allows you to customize the appearance of the component. Note: You can't customize the appearance of the iframe content itself. This is controlled by the card issuer.

- **options.colorScheme**`string`

 Allows you to set the root [color-scheme](https://developer.mozilla.org/en-US/docs/Web/CSS/Reference/Properties/color-scheme) for the iframe document. For a seamless transparent background, use the same color scheme as the parent document.

- **options.size**`{ width: string, height: string }`

 This size of the 3D Secure iframe. Card issuers are required to support content at 250x400, 390x400, 500x600, 600x400. The default size is 500x600.

- **options.failOnChallenge**`Boolean | () => Boolean | () => Promise<Boolean>`

 If set to true, the component will fail 3DS authentication when a challenge is requested and no challenge will be shown. Alternatively, you can provide a function which will be called when a challenge is requested. If the function returns true 3DS authentication will fail, if it returns false the challenge will be shown.

## [Utilities](https://docs.evervault.com/sdks/react#utilities)

---

### [isScriptLoadError](https://docs.evervault.com/sdks/react#isscriptloaderror)

---

The `isScriptLoadError` function can be used to determine if an error was caused by the Evervault.js browser script failing to load.

```jsx
1<EvervaultProvider teamId="..." appId="..." onLoadError={(error) => {
2  if (isScriptLoadError(error)) {
3    console.error("Failed to load for reason:", error.code, error.message);
4  } else {
5    console.error("An error occurred:", error);
6  }
7}}>
```

#### Known Error Codes

- **window\_not\_available**

 The window object isn't available.

- **head\_or\_body\_not\_found**

 The document's head or body element wasn't found to mount the Evervault script tag.

- **script\_error**

 The <script> tag encountered an error when loading the Evervault script.

- **timed\_out**

 The script failed to load before the specified [loadTimeout](https://docs.evervault.com/sdks/react#evervault-provider-loadtimeout) period.

- **evervault\_not\_available**

 The Evervault object wasn't available after the script loaded.

- **amd\_module\_not\_exported**

 When using the AMD module loader, the Evervault module wasn't available after the script loaded.

- **amd\_module\_error**

 The AMD module loader encountered an error when loading the Evervault module.

## [Content Security Policy (CSP)](https://docs.evervault.com/sdks/react#content-security-policy-csp)

---

If you are using a Content Security Policy (CSP), you will need to add the following directives to allow the Evervault SDK to function correctly.

```text
1script-src https://js.evervault.com;
2connect-src https://keys.evervault.com https://api.evervault.com;
3frame-src https://ui-components.evervault.com;
```