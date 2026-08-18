# Source: https://docs.evervault.com/sdks/react-native

# React Native

React Native

[GitHub](https://github.com/evervault/evervault-js/tree/master/packages/react-native-v2) [NPM](https://www.npmjs.com/package/@evervault/react-native)

## [Installation](https://docs.evervault.com/sdks/react-native#installation)

---

Our React Native SDK is distributed via [npm](https://www.npmjs.com/), and can be installed using your preferred package manager. The [react-native-webview](https://www.npmjs.com/package/react-native-webview) package is a peer dependency and will need to be installed as well.

npmyarnExpo

```bash
1npm install @evervault/react-native react-native-webview@13
```

### Compatibility

Our React Native SDK requires [React Native 0.76](https://reactnative-archive-august-2025.netlify.app/docs/0.76/getting-started) or higher. We recommend upgrading if possible.

If you are unable to upgrade, you will need to use our [legacy React Native SDK](https://docs.evervault.com/sdks/react-native-legacy).

### [Linking](https://docs.evervault.com/sdks/react-native#linking)

---

This package supports [autolinking](https://github.com/react-native-community/cli/blob/master/docs/autolinking.md).

### [Expo](https://docs.evervault.com/sdks/react-native#expo)

---

This library has native code, so it does not work with [Expo Go](https://expo.dev/go). However, you can install it using a [custom development build](https://docs.expo.dev/develop/development-builds/create-a-build/).

### [Proguard Rules](https://docs.evervault.com/sdks/react-native#proguard-rules)

---

If you are using code shrinking with ProGuard for Android, you will need to specify exclusion rules for several Evervault dependencies. The required ProGuard rules can be found in our [Android SDK docs](https://docs.evervault.com/sdks/android#proguard-rules).

## [Quickstart](https://docs.evervault.com/sdks/react-native#quickstart)

---

### [Add the EvervaultProvider](https://docs.evervault.com/sdks/react-native#add-the-evervaultprovider)

---

Wrap your app with the [<EvervaultProvider />](https://docs.evervault.com/sdks/react-native#evervault-provider) component and pass your Team and App ID as props.

Your Team and App ID can be found in the [Evervault Dashboard](https://app.evervault.com).

```tsx
1import { EvervaultProvider } from "@evervault/react-native";
2
3function App() {
4  return (
5    <EvervaultProvider teamId="team_id" appId="app_id">
6      <YourApp />
7    </EvervaultProvider>
8  );
9}
```

### [Collect Card Data](https://docs.evervault.com/sdks/react-native#collect-card-data)

---

You can use the [<Card />](https://docs.evervault.com/sdks/react-native#card) component to collect card data securely.

```tsx
1import { Card, type CardPayload } from "@evervault/react-native";
2import { Button, Form } from "@your/ui";
3
4function CardForm({ onSubmit }: CardFormProps) {
5  const [data, setData] = useState<CardPayload | null>(null);
6
7  return (
8    <Form>
9      <Card onChange={setData}>
10        <Card.Number />
11        <Card.Expiry />
12        <Card.Cvc />
13        <Card.Holder />
14      </Card>
15
16      <Button disabled={!data?.isValid || !data?.isComplete} onPress={onSubmit}>
17        Pay
18      </Button>
19    </Form>
20  );
21}
```

If you don't need to collect all four types of supported Card Data, you can omit the relevant components.

However, the components cannot be used individually outside of the `<Card />` component.

### [Perform 3D Secure Authentication](https://docs.evervault.com/sdks/react-native#perform-3d-secure-authentication)

---

You can use the [<ThreeDSecure />](https://docs.evervault.com/sdks/react-native#three-d-secure) component in combination with the Evervault API to perform 3DS authentications.

In order to use the 3DS component you must first [create a 3DS session on your backend](https://docs.evervault.com/api#createThreeDSSession) and pass it to your frontend. You can then use the [<ThreeDSecure.Frame />](https://docs.evervault.com/sdks/react-native#three-d-secure-frame) component to display the 3DS webview.

```tsx
1import { ThreeDSecure, useThreeDSecure } from "@evervault/react-native";
2import { createThreeDSecureSession } from "@your/api";
3import { Button, Form, Modal } from "@your/ui";
4
5function Checkout({ onSuccess, onFailure, onError }: CheckoutProps) {
6  const tds = useThreeDSecure();
7
8  async function handlePayment() {
9    // Create a 3DS session on your backend
10    const sessionId = await createThreeDSecureSession();
11
12    tds.start(sessionId, {
13      onSuccess,
14      onFailure,
15      onError,
16    });
17  }
18
19  return (
20    <Form>
21      <Button onPress={handlePayment}>Pay</Button>
22
23      <ThreeDSecure state={tds}>
24        <Modal onRequestClose={() => tds.cancel()}>
25          <ThreeDSecure.Frame />
26        </Modal>
27      </ThreeDSecure>
28    </Form>
29  );
30}
```

## [Components](https://docs.evervault.com/sdks/react-native#components)

---

### [<EvervaultProvider />](https://docs.evervault.com/sdks/react-native#evervaultprovider-)

---

Wraps your app in a new Evervault context, scoped to a specific team and app.

```tsx
1import { EvervaultProvider } from "@evervault/react-native";
2
3function App() {
4  return (
5    <EvervaultProvider teamId="team_123" appId="app_123">
6      <YourApp />
7    </EvervaultProvider>
8  );
9}
```

#### Props

- **teamId**Required

 The Team ID found in the [Evervault Dashboard](https://app.evervault.com).

- **appId**Required

 The App ID found in the [Evervault Dashboard](https://app.evervault.com).

### [<Card />](https://docs.evervault.com/sdks/react-native#card-)

---

The Card component is used to securely collect cardholder data from your users.

```tsx
1import { Card, type CardPayload } from "@evervault/react-native";
2
3function CardForm() {
4  const [data, setData] = useState<CardPayload | null>(null);
5
6  return (
7    <Card onChange={setData}>
8      <Card.Number />
9    </Card>
10  );
11}
```

It is a wrapper component that manages the state of the child input components:

- [<Card.Holder />](https://docs.evervault.com/sdks/react-native#card-holder)
- [<Card.Number />](https://docs.evervault.com/sdks/react-native#card-number)
- [<Card.Expiry />](https://docs.evervault.com/sdks/react-native#card-expiry)
- [<Card.Cvc />](https://docs.evervault.com/sdks/react-native#card-cvc)

You do not have to render all of the available child input components as children. For example, if you only need to collect a card number and expiry, you can omit the Card.Cvc and Card.Holder components.

The `onComplete` field will be `true` once all **rendered** fields are filled out successfully with valid values.

#### Props

- **acceptedBrands**`CardBrandName[]`

 An array of card brands that are accepted. If not provided, all brands are accepted. Possible values are 'american-express', 'visa', 'mastercard', 'discover', 'jcb', 'diners-club', 'unionpay', 'maestro', 'mir', 'elo', 'hipercard', 'hiper', 'szep', 'uatp', 'rupay'.

- **defaultValues**`CardForm`

 Default values for the card fields.

 Show properties

 - **name**`string`

 The card holder name.

 - **number**`string`

 The unencrypted card number field.

 - **expiry**`string`

 The expiry date for the card. Takes the format MMYY

 - **cvc**`string`

 The unencrypted three (or four) digit CVC code for the card.

- **validationMode**`'onChange' | 'onBlur' | 'onTouched' | 'all'`

 The validation mode for the card fields. Defaults to `all`.

- **onChange**`(payload: CardPayload) => void`

 A callback function that is called whenever the card data changes.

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

- **onError**`(error: Error) => void`

 A callback function that is called when a native error occurs.

#### [Ref](https://docs.evervault.com/sdks/react-native#ref)

---

The `Card` component exposes an imperative handle using `ref`.

```tsx
1import { useRef } from "react";
2import { Card } from "@evervault/react-native";
3
4function CardForm() {
5  const cardRef = useRef<Card>(null);
6
7  return (
8    <Card ref={cardRef}>
9      <Card.Number />
10    </Card>
11  );
12}
```

###### Methods

- **reset()**`() => void`

 Resets the form to its default values and state.

### [<Card.Holder />](https://docs.evervault.com/sdks/react-native#cardholder-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native#card) to collect the name of a card holder.

```tsx
1import { Card } from "@evervault/react-native";
2
3function CardForm() {
4  return (
5    <Card>
6      <Card.Holder placeholder="Johnny Appleseed" />
7    </Card>
8  );
9}
```

#### Props

- **placeholder**`string`

 The placeholder text to display in the input field.

### [<Card.Number />](https://docs.evervault.com/sdks/react-native#cardnumber-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native#card) to collect the card number.

```tsx
1import { Card } from "@evervault/react-native";
2
3function CardForm() {
4  return (
5    <Card>
6      <Card.Number placeholder="1234 1234 1234 1234" />
7    </Card>
8  );
9}
```

#### Props

- **placeholder**`string`

 The placeholder text to display in the input field.

- **obfuscateValue**`boolean | string`

 If `true`, all but the first 6 characters of the card number will be obfuscated. If a string is provided, it will be used as the obfuscation character (defaults to `•`).

### [<Card.Expiry />](https://docs.evervault.com/sdks/react-native#cardexpiry-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native#card) to collect the expiry date of a card.

```tsx
1import { Card } from "@evervault/react-native";
2
3function CardForm() {
4  return (
5    <Card>
6      <Card.Number />
7      <Card.Expiry placeholder="MM / YY" />
8    </Card>
9  );
10}
```

#### Props

- **placeholder**`string`

 The placeholder text to display in the input field.

### [<Card.Cvc />](https://docs.evervault.com/sdks/react-native#cardcvc-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native#card) to collect the CVC code of a card.

```tsx
1import { Card } from "@evervault/react-native";
2
3function CardForm() {
4  return (
5    <Card>
6      <Card.Number />
7      <Card.Cvc placeholder="CVC" />
8    </Card>
9  );
10}
```

#### Props

- **placeholder**`string`

 The placeholder text to display in the input field.

- **obfuscateValue**`boolean | string`

 If `true`, all of the CVC will be obfuscated. If a string is provided, it will be used as the obfuscation character (defaults to `•`).

### [<ThreeDSecure />](https://docs.evervault.com/sdks/react-native#threedsecure-)

---

The ThreeDSecure component is used to provide access to the 3DS authentication process.

This component allows you to use the [<ThreeDSecure.Frame />](https://docs.evervault.com/sdks/react-native#three-d-secure-frame) component to display the 3DS webview. Any custom components you want to display alongside the 3DS webview should be wrapped in the ThreeDSecure component.

It should be used in combination with the [useThreeDSecure](https://docs.evervault.com/sdks/react-native#use-three-d-secure) hook.

#### Props

- **state**Required`ThreeDSecureState`

 The 3DS state object returned by the [useThreeDSecure](https://docs.evervault.com/sdks/react-native#use-three-d-secure) hook.

### [<ThreeDSecure.Frame />](https://docs.evervault.com/sdks/react-native#threedsecureframe-)

---

The ThreeDSecure.Frame component is used to display the 3DS webview, which will handle the authentication process.

If the user closes the frame before completion, you will need to use the `cancel()` method (from the [useThreeDSecure](https://docs.evervault.com/sdks/react-native#usethreedsecure) hook) to properly close the webview and clean up the session.

```tsx
1import { ThreeDSecure, useThreeDSecure } from "@evervault/react-native";
2import { createThreeDSSession } from "@your/api";
3import { Button, Form, Modal } from "@your/ui";
4
5function CustomCheckout() {
6  const tds = useThreeDSecure();
7
8  async function handlePayment() {
9    // Create a 3DS session on your backend
10    const sessionId = await create3DSecureSession();
11
12    tds.start(sessionId, {
13      onSuccess: () => {
14        console.log("3DS successful");
15      },
16      onFailure: (error: Error) => {
17        console.error("3DS failed", error);
18      },
19      onError: (error: Error) => {
20        console.warn("3DS errored", error);
21      },
22    });
23  }
24
25  return (
26    <Form>
27      <Button onPress={handlePayment}>Pay</Button>
28
29      <ThreeDSecure state={tds}>
30        <Modal onRequestClose={tds.cancel}>
31          <ThreeDSecure.Frame />
32        </Modal>
33      </ThreeDSecure>
34    </Form>
35  );
36}
```

#### Props

- **style**`StyleProp<ViewStyle>`

 Style applied to the WebView container.

###### Parameters

- **session**Required`string`

 The 3D Secure session ID.

- **options**`ThreeDSSessionOptions`

 The options for the 3DS authentication process.

 Show properties

 - **failOnChallenge**`boolean | () => Promise<boolean>`

 If set to true (or a function that returns true), the authentication will fail if a challenge is required.

 - **onRequestChallenge**`(event: ThreeDSecureEvent) => void`

 The `requestChallenge` event will be fired if the 3DS authentication process requires a challenge. If you'd like to fail the authentication, you should call `preventDefault` on the passed event.

 - **onSuccess**`() => void`

 The 'success' event will be fired once the 3DS authentication process has been completed successfully. You should use this event to trigger your backend to finalize the payment. Your backend can use the [Retrieve 3DS Session endpoint](https://docs.evervault.com/api#retrieveThreeDSSession) to retrieve the cryptogram for the session and complete the payment.

 - **onFailure**`(error: Error) => void`

 The 'failure' event will be fired if the 3DS authentication process fails. You should use this event to handle the failure and inform the user and prompt them to try again. If the user cancels the 3DS authentication process this event will be fired.

 - **onError**`(error: Error) => void`

 The error event will be fired if the component fails to load.

## [Hooks](https://docs.evervault.com/sdks/react-native#hooks)

---

### [useEvervault](https://docs.evervault.com/sdks/react-native#useevervault)

---

The `useEvervault` hook is used to access the current Evervault scope in context.

Any component that uses this hook must be wrapped in the [<EvervaultProvider />](https://docs.evervault.com/sdks/react-native#evervault-provider) component.

```tsx
1import { useEvervault } from "@evervault/react-native";
2import { Button, Text, TextInput, View } from "react-native";
3
4function YourApp() {
5  const { teamId, appId, encrypt } = useEvervault();
6
7  const [data, setData] = useState("");
8  const [encryptedData, setEncryptedData] = useState("");
9
10  async function handleEncrypt() {
11    const encrypted = await encrypt(data);
12    setEncryptedData(encrypted);
13  }
14
15  return (
16    <View>
17      <Text>
18        Encrypting data for team {teamId} and app {appId}
19      </Text>
20
21      <TextInput value={data} onChangeText={setData} />
22      <Button title="Encrypt" onPress={handleEncrypt} />
23
24      <Text>Encrypted Data: {encryptedData}</Text>
25    </View>
26  );
27}
```

#### [Returns](https://docs.evervault.com/sdks/react-native#returns)

---

##### [encrypt](https://docs.evervault.com/sdks/react-native#encrypt)

Encrypts the provided data using native encryption modules and the Evervault API.

###### Parameters

- **data**Required`string | number | boolean | object | array`

 The data to encrypt.

### [useThreeDSecure](https://docs.evervault.com/sdks/react-native#usethreedsecure)

---

The `useThreeDSecure` hook is used to manage the 3DS authentication process.

The hook returns an object with `start()` and `cancel()` methods. The returned object should be used with the [<ThreeDSecure />](https://docs.evervault.com/sdks/react-native#three-d-secure) component.

#### Options

- **failOnChallenge**`boolean | () => Promise<boolean>`

 If set to true (or a function that returns true), the authentication will fail if any sessions require a challenge. Can be overridden on a per-session basis by the failOnChallenge option passed to the `start()` method.

#### [Returns](https://docs.evervault.com/sdks/react-native#returns)

---

##### [start](https://docs.evervault.com/sdks/react-native#start)

The start function is used to kick off the 3DS authentication process.

###### Parameters

- **sessionId**Required`string`

 The 3DS session ID. A 3DS session can be created using the [Evervault API](https://docs.evervault.com/api#createThreeDSSession).

- **options**`ThreeDSSessionOptions`

 The options for the 3DS authentication process.

 Show properties

 - **failOnChallenge**`boolean | () => Promise<boolean>`

 If set to true (or a function that returns true), the authentication will fail if a challenge is required.

 - **onRequestChallenge**`(event: ThreeDSecureEvent) => void`

 The `requestChallenge` event will be fired if the 3DS authentication process requires a challenge. If you'd like to fail the authentication, you should call `preventDefault` on the passed event.

 - **onSuccess**`() => void`

 The 'success' event will be fired once the 3DS authentication process has been completed successfully. You should use this event to trigger your backend to finalize the payment. Your backend can use the [Retrieve 3DS Session endpoint](https://docs.evervault.com/api#retrieveThreeDSSession) to retrieve the cryptogram for the session and complete the payment.

 - **onFailure**`(error: Error) => void`

 The 'failure' event will be fired if the 3DS authentication process fails. You should use this event to handle the failure and inform the user and prompt them to try again. If the user cancels the 3DS authentication process this event will be fired.

 - **onError**`(error: Error) => void`

 The error event will be fired if the component fails to load.

##### [cancel](https://docs.evervault.com/sdks/react-native#cancel)

The `cancel()` function is used to cancel the ongoing 3DS authentication process. This can be particularly useful for canceling a session when a custom cancel button is triggered.

##### [session](https://docs.evervault.com/sdks/react-native#session)

The current `ThreeDSecureSession` object, or `null` if no session was created.

##### [isVisible](https://docs.evervault.com/sdks/react-native#isvisible)

A boolean indicating whether the 3DS webview should currently be rendered. Use this to conditionally display the `ThreeDSecure` component and its children.

## [V2 Migration Guide](https://docs.evervault.com/sdks/react-native#v2-migration-guide)

---

If your app currently uses the older `@evervault/evervault-react-native` package, you can follow [our migration guide](https://docs.evervault.com/sdks/react-native/v2-migration) to upgrade to the new package.