# Source: https://docs.evervault.com/sdks/react-native-legacy

# React Native SDK (Legacy)

React Native SDK (Legacy)

[GitHub](https://github.com/evervault/evervault-js/tree/master/packages/react-native) [NPM](https://www.npmjs.com/package/@evervault/evervault-react-native)

## Deprecated

This is the legacy version of our React Native SDK. It is no longer actively maintained. If you are on React Native 0.76 or higher you can migrate to our new [React Native SDK](https://docs.evervault.com/sdks/react-native#migration-guide).

You can use our React Native SDK to:

- Encrypt data client-side
- Collect Card Data securely
- Perform 3D Secure authentication

## [Quickstart](https://docs.evervault.com/sdks/react-native-legacy#quickstart)

---

### [Install SDK](https://docs.evervault.com/sdks/react-native-legacy#install-sdk)

---

Our React Native SDK is distributed via `npm`, and can be installed using your preferred package manager.

```bash
1## Using npm
2npm install @evervault/evervault-react-native
3
4## Using yarn
5yarn add @evervault/evervault-react-native
```

### [Add the EvervaultProvider](https://docs.evervault.com/sdks/react-native-legacy#add-the-evervaultprovider)

---

Wrap your app with the `EvervaultProvider` component and pass your Team and App ID as props.

Your Team and App ID can be found in the [Evervault Dashboard](https://app.evervault.com).

```tsx
1import { EvervaultProvider } from "@evervault/evervault-react-native";
2
3function App() {
4  return (
5    <EvervaultProvider teamId="team_id" appId="app_id">
6      <YourApp />
7    </EvervaultProvider>
8  );
9}
```

### [Collect card data](https://docs.evervault.com/sdks/react-native-legacy#collect-card-data)

---

You can use the `<Card />` component to collect card data securely.

```tsx
1import { Card, type CardPayload } from "@evervault/evervault-react-native";
2
3function CardData() {
4  const [cardData, setCardData] = useState<CardPayload | undefined>(undefined);
5
6  const handleCardChange = (card: CardPayload) => {
7    if (card.isComplete) {
8      // note that the user can enter further data even when the Card is in a complete state.
9      // For example entering the remainder of their name after the first few characters.
10      console.log("Card is complete!");
11    }
12
13    setCardData(card);
14  };
15
16  return (
17    <Card onChange={handleCardChange}>
18      <Card.Number />
19      <Card.Expiry />
20      <Card.CVC />
21      <Card.Holder />
22    </Card>
23  );
24}
```

If you don't need to collect all four types of supported Card Data, you can omit the relevant components.

However, the components cannot be used individually outside of the `<Card />` component.

### [Perform 3D Secure Authentication](https://docs.evervault.com/sdks/react-native-legacy#perform-3d-secure-authentication)

---

You can use the [`<ThreeDSecure />`](https://docs.evervault.com/sdks/react-native-legacy#three-d-secure) component in combination with the Evervault API to perform 3DS authentications. In order to use the 3DS component you must first [create a 3DS session on your backend](https://docs.evervault.com/api#createThreeDSSession) and pass it to your frontend. You can then use the [`<ThreeDSecure.Frame>`](https://docs.evervault.com/sdks/react-native-legacy#three-d-secure-frame) component to display the 3DS webview.

```tsx
1import {
2  ThreeDSecure,
3  useThreeDSecure,
4} from "@evervault/evervault-react-native";
5import { createThreeDSSession, finalizePayment } from "./api";
6import { Modal, TouchableOpacity, Text, View } from "react-native";
7
8function Checkout() {
9  const tds = useThreeDSecure();
10
11  const handlePayment = async () => {
12    // Create a 3DS session on your backend
13    const sessionId = await create3DSecureSession();
14
15    tds.start(sessionId, {
16      onSuccess: () => {
17        console.log("3DS successful");
18      },
19      onFailure: (error: Error) => {
20        console.error("3DS failed", error);
21      },
22      onError: (error: Error) => {
23        console.log("3DS errored", error);
24      },
25    });
26  };
27
28  const close3DS = async () => {
29    await tds.cancel();
30  };
31
32  return (
33    <ThreeDSecure state={tds}>
34      <Modal animationType="slide" transparent={true}>
35        <View style={[styles.modalContainer]}>
36          <View style={[styles.modalContent]}>
37            <View style={[styles.titleBar]}>
38              <TouchableOpacity style={[styles.closeButton]} onPress={close3DS}>
39                <Text style={[styles.closeButtonText]}>"X"</Text>
40              </TouchableOpacity>
41              <Text style={[styles.titleText]}>"Verification"</Text>
42            </View>
43            <ThreeDSecure.Frame />
44          </View>
45        </View>
46      </Modal>
47    </ThreeDSecure>
48  );
49}
```

### [Proguard Rules](https://docs.evervault.com/sdks/react-native-legacy#proguard-rules)

---

If you are using code shrinking with ProGuard for Android, you will need to specify exclusion rules for several Evervault dependencies. The required ProGuard rules can be found in [our Android SDK docs](https://docs.evervault.com/sdks/android#proguard-rules).

## [Reference](https://docs.evervault.com/sdks/react-native-legacy#reference)

---

### [<EvervaultProvider />](https://docs.evervault.com/sdks/react-native-legacy#evervaultprovider-)

---

```tsx
1import { EvervaultProvider } from "@evervault/evervault-react-native";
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

- **teamId**Required`string`

 The Team ID found in the [Evervault Dashboard](https://app.evervault.com).

- **appId**Required`string`

 The App ID found in the [Evervault Dashboard](https://app.evervault.com).

### [CardPayload](https://docs.evervault.com/sdks/react-native-legacy#cardpayload)

---

```tsx
1import { type CardPayload } from "@evervault/evervault-react-native";
```

The Payload returned by the onChange callback of the `<Card />` component.

#### Properties

- **card.name**`string`

 The card holder name.

- **card.number**`string`

 The encrypted card number. This will only be present if the number is valid.

- **card.brand**`string`

 The global payment card brand associated with the card.

- **card.localBrands**`Array<String>`

 The local payment card brands that are accepted by the card

- **card.lastFour**`string`

 The last 4 digits of the card. This will only be present if the number is valid.

- **card.bin**`string`

 The bin for the card. This will only be present if the number id valid.

- **card.expiry.month**`string`

 The month for the card expiry field.

- **card.expiry.year**`string`

 The year for the card expiry field.

- **card.cvc**`string`

 The encrypted card CVC.

- **card.errors**`Object`

 Validation errors related to the card details.

- **card.isValid**`boolean`

 Whether or not there are any errors shown in the component.

- **card.isComplete**`boolean`

 Whether or not all of the fields have been filled out successfully with valid values.

### [<Card />](https://docs.evervault.com/sdks/react-native-legacy#card-)

---

```tsx
1import {
2  init,
3  Card,
4  type CardPayload,
5} from "@evervault/evervault-react-native";
6
7function App() {
8  const submitCardData = (payload: CardPayload) => {
9    console.log("Card Data", payload);
10  };
11
12  useEffect(() => {
13    init("team_id", "app_id");
14  }, []);
15
16  return (
17    <Card>
18      <Text>Card Number</Text>
19      <Card.Number />
20    </Card>
21  );
22}
```

The Card component is used to collect card data securely. It is a wrapper component that manages the state of the child components.

Make sure you have initialized the Evervault SDK before using the Card component.

You may render some or all of the available Card Sub-Components.

The `isComplete` field of the payload will be `true` when all of the **currently rendered** fields are filled out successfully with valid values. For example, if you were to omit the `<Card.CVC />` component and render the `<Card.Number />`, `<Card.Expiry />` and `<Card.Holder />` components. The `isComplete` field will be true, when the three rendered components have valid values.

#### Props

- **config**`CardConfig`

 The config for the card component.

 Show properties

 - **acceptedBrands**`Array<CardBrandName>`

 An array of card brands that are accepted. If not provided, all brands are accepted. Possible values are 'american-express', 'visa', 'mastercard', 'discover', 'jcb', 'diners-club', 'unionpay', 'maestro', 'mir', 'elo', 'hipercard', 'hiper', 'szep', 'uatp', 'rupay'.

- **initialValue**`CardForm`

 Initial Values for the card fields.

 Show properties

 - **number**`String`

 The unencrypted card number field.

 - **expiry**`String`

 The expiry date for the card. Takes the format MMYY

 - **cvc**`String`

 The unencrypyted three digit CVC code for the card.

 - **holder**`String`

 The card holder name.

- **onChange**`(payload: CardPayload) => void`

 A callback function that is called whenever the card data changes.

- **style**`StyleProp<TextStyle>`

 The style to apply to the container component.

### [Card Input Components](https://docs.evervault.com/sdks/react-native-legacy#card-input-components)

---

The `Card` component has support for collecting Card Number, Expiry, CVC and Card Holder information. These components accept almost all the same properties as the standard React Native TextInput component.

```ts
1import { type TextInputProps } from "react-native";
2
3// Props accepted by the Card Input Components
4Omit<
5  TextInputProps,
6  "onChange" | "onChangeText" | "inputMode" | "autoComplete" | "value"
7>;
```

### [<Card.Number />](https://docs.evervault.com/sdks/react-native-legacy#cardnumber-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native-legacy#card) to collect a card number.

```tsx
1import { Card } from "@evervault/evervault-react-native";
2
3function App() {
4  return (
5    <Card>
6      <Card.Number
7        autofocus
8        placeholder="4242 4242 4242 4242"
9        style={{ borderWidth: 1 }}
10      />
11    </Card>
12  );
13}
```

### [<Card.Expiry />](https://docs.evervault.com/sdks/react-native-legacy#cardexpiry-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native-legacy#card) to collect a card expiry.

```tsx
1import { Card } from "@evervault/evervault-react-native";
2
3function App() {
4  return (
5    <Card>
6      <Card.Number />
7      <Card.Expiry placeholder="MM / YY" />
8    </Card>
9  );
10}
```

### [<Card.CVC />](https://docs.evervault.com/sdks/react-native-legacy#cardcvc-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native-legacy#card) to collect a card CVC.

```tsx
1import { Card } from "@evervault/evervault-react-native";
2
3function App() {
4  return (
5    <Card>
6      <Card.Number />
7      <Card.CVC placeholder="123" />
8    </Card>
9  );
10}
```

### [<Card.Holder />](https://docs.evervault.com/sdks/react-native-legacy#cardholder-)

---

Used as a child of [<Card />](https://docs.evervault.com/sdks/react-native-legacy#card) to collect the name of a card holder.

```tsx
1import { Card } from "@evervault/evervault-react-native";
2
3function App() {
4  return (
5    <Card>
6      <Card.Number />
7      <Card.Holder placeholder="John Doe" />
8    </Card>
9  );
10}
```

### [useThreeDSecure()](https://docs.evervault.com/sdks/react-native-legacy#usethreedsecure)

---

The `useThreeDSecure` hook is used to manage the 3DS authentication process. It returns an object with `start()` and `cancel()` methods. The returned object should be used with the [`<ThreeDSecure />`](https://docs.evervault.com/sdks/react-native-legacy#three-d-secure) component.

#### [Returns](https://docs.evervault.com/sdks/react-native-legacy#returns)

---

##### [start()](https://docs.evervault.com/sdks/react-native-legacy#start)

The start function is used to kick off the 3DS authentication process.

###### Parameters

- **sessionId**Required`String`

 The 3DS session ID. A 3DS session can be created using the [Evervault API](https://docs.evervault.com/api#createThreeDSSession).

- **callbacks**Required`ThreeDSSessionCallbacks`

 The callbacks to be called when the 3DS authentication process is finished.

 Show properties

 - **onSuccess**`Function`

 The 'success' event will be fired once the 3DS authentication process has been completed successfully. You should use this event to trigger your backend to finalize the payment. Your backend can use the [Retrieve 3DS Session](https://docs.evervault.com/api#retrieveThreeDSSession) endpoint to retrieve the cryptogram for the session and complete the payment.

 - **onFailure**`Function`

 The 'failure' event will be fired if the 3DS authentication process fails. You should use this event to handle the failure and inform the user and prompt them to try again. If the user cancels the 3DS authentication process this event will be fired.

 - **onError**`Function`

 The error event will be fired if the component fails to load.

##### [cancel()](https://docs.evervault.com/sdks/react-native-legacy#cancel)

The `cancel()` function is used to cancel the ongoing 3DS authentication process. This can be particularly useful for canceling a session when a custom cancel button is triggered.

### [<ThreeDSecure />](https://docs.evervault.com/sdks/react-native-legacy#threedsecure-)

---

This is a provider module which provides access to the 3DS authentication process. It should be used in combination with the [`useThreeDSecure`](https://docs.evervault.com/sdks/react-native-legacy#usethreedsecure) hook. The `<ThreeDSecure />` provider component allows you to use the [`<ThreeDSecure.Frame>`](https://docs.evervault.com/sdks/react-native-legacy#three-d-secure-frame) component to display the 3DS webview. Any custom components you want to display alongside the 3DS webview should be wrapped in the `<ThreeDSecure />` component.

#### Props

- **state**`ThreeDSecureState`

 The 3DS session state returned from the [`useThreeDSecure`](https://docs.evervault.com/sdks/react-native-legacy#useThreeDSecure) hook.

### [<ThreeDSecure.Frame />](https://docs.evervault.com/sdks/react-native-legacy#threedsecureframe-)

---

The `<ThreeDSecure.Frame />` component is used to display the 3DS webview inside your own custom components. It is available within the [`<ThreeDSecure />`](https://docs.evervault.com/sdks/react-native-legacy#three-d-secure) provider component. It should be used in combination with the [`useThreeDSecure`](https://docs.evervault.com/sdks/react-native-legacy#usethreedsecure) hook. The component returns a webview which will handle the authentication process. You will need to use the `cancel()` method, returned from the [`useThreeDSecure`](https://docs.evervault.com/sdks/react-native-legacy#usethreedsecure) hook, to handle the user closing the 3DS webview before completion.

```tsx
1import { ThreeDSecure, useThreeDSecure} from '@evervault/evervault-react-native';
2import { createThreeDSSession, finalizePayment } from "./api"
3import { CustomIcon } from "./CustomIcon"
4
5function CustomCheckout() {
6  const tds = useThreeDSecure();
7
8  const handlePayment = async () => {
9    // Create a 3DS session on your backend
10    const sessionId = await create3DSecureSession();
11
12    tds.start(sessionId, {
13      onSuccess: () => {
14        console.log("3DS successful");
15        setPaymentStatus("success");
16      },
17      onFailure: (error: Error) => {
18        console.error("3DS failed", error);
19        setPaymentStatus("failed");
20      },
21      onError: (error: Error) => {
22        console.log("3DS errored", error);
23        setPaymentStatus("failed");
24      },
25    });
26  }
27
28  const cancelSession = async () => {
29    await tds.cancel();
30  };
31
32  return (
33    <ThreeDSecure state={tds}>
34      <View>
35        <CustomIcon onPress={cancelSession}> // Use ThreeDSecure.Frame to display the 3DS webview with your own components
36        <ThreeDSecure.Frame />
37      </View>
38    </ThreeDSecure>
39  );
40}
```

### [encrypt()](https://docs.evervault.com/sdks/react-native-legacy#encrypt)

---

```tsx
1import { encrypt } from "@evervault/evervault-react-native";
2
3async function encryptData(data: string) {
4  try {
5    const encrypted = await encrypt(data);
6    console.log("Encrypted Data", encrypted);
7  } catch (err) {
8    console.log("There was an error encrypting the data");
9  }
10}
```

###### Parameters

- **data**Required`any`

 The data to encrypt.

On iOS you can pass data types like Booleans, Objects and Arrays to the encrypt function. The full list of supported data types can be found in our [iOS SDK Documentation](https://docs.evervault.com/sdks/ios#encrypting-data).

Currently on Android only encrypting Strings is supported.

### [init()](https://docs.evervault.com/sdks/react-native-legacy#init)

---

###### Deprecated

The init method has been deprecated and will be removed from the Evervault SDK in a future release.

Use the [EvervaultProvider](https://docs.evervault.com/sdks/react-native-legacy#evervault-provider) component to initialize the Evervault SDK instead.

```tsx
1import { init } from "@evervault/evervault-react-native";
2
3function App() {
4  useEffect(() => {
5    init("team_id", "app_id");
6  }, []);
7}
```

The init function initializes the Evervault SDK with your Team and App ID. You only need to do this once in your application, but must run the command before using any other Evervault functions or components.

###### Parameters

- **teamId**Required`String`

 The Team ID found in the [Evervault Dashboard](https://app.evervault.com).

- **appId**Required`String`

 The App ID found in the [Evervault Dashboard](https://app.evervault.com).