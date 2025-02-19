This package exposes a set of typescript-ready Express Middlewares / routers to let you focus on your business logic integration.
In this document, they are organized per Apple Service.

Before using this library, a look at the Apple [Documentation for Wallet webservice](https://developer.apple.com/documentation/walletpasses/adding_a_web_service_to_update_passes) is suggested, in order to understand how the business logic should be developed and how data should be saved.

### Middlewares

Each endpoint documented by Apple in its documentation can be seen as a Router as you might not want add all of them, or add them conditionally based on the environment. They are also organized by endpoint version and by endpoint name.

This package is studied to be compatible only with ESM.
It exposes the following entry points in `package.json`:

```json
{
	".": "./lib/index.js",
	"./v1": "./lib/middlewares/v1/index.js",
	"./v1/*": "./lib/middlewares/v1/*"
}
```

Therefore they can be imported in the following ways:

```js
import { v1 } from "express-passkit-webservice";
import { ... } from "express-passkit-webservice/v1";
import logRouter from "express-passkit-webservice/v1/log.js";
```

and can be added to Express in the following way, through the direct entry point:

```js
app.use((await import("express-passkit-webservice/v1/registration.js").default({
   ...middlewareOpts
}));
```

or

```js
import registrationRouter from "express-passkit-webservice/v1/registration.js";

app.use(registrationRouter({
   ...middlwareOpts
}));
```

> [!NOTE]  
> Custom prefixes can be used as well, like follows. However, you need to pay attention that your `pass.json` will include such custom prefix as well, inside the `webServiceURL`
> ```js
> import registrationRouter from "express-passkit-webservice/v1/registration.js";
>
> app.use("/apple/wallet/", registrationRouter({
>    ...middlewareOpts
> }));
> ```


Each middleware accepts some mandatory callbacks. If not provided, the router will throw a `HandlerNotFoundError`.

#### Validation and authentication

Some endpoints require, by Apple specification, a token to be set in the `pass.json` file inside the `.pkpass` bundle.
In order to let you implement your own token validation logic, some middlewares allow you to specify an async function, that will let you implement the token validation logic.

A light validation is performed directly by the middlewares by looking at the Authorization Schema for it to be `ApplePass`.

### Using with NestJS

This package is fully compatible with a NestJS application that uses `@nestjs/platform-express` (the default). Middlewares can be imported as specified above in the `src/main.ts` file, in the `boostrap()` function, where the app gets created.

```ts
/** src/main.ts **/

async function bootstrap() {
	const app = await NestFactory.create(AppModule);

	app.use(
		"/pass", /** Custom prefix, if desired **/
		(await import("express-passkit-webservice/v1/registration.js")).default({
			async onRegister(
				deviceLibraryIdentifier,
				passTypeIdentifier,
				serialNumber,
				pushToken,
			) {
				/** Your implementation **/
			},
			async onUnregister(
				deviceLibraryIdentifier,
				passTypeIdentifier,
				serialNumber,
			) {
				/** Your implementation **/
			},
			async tokenVerifier(token) {
				console.log("Verifying token", token);
				return true;
			},
		}),
	);

	await app.listen(process.env.PORT ?? 3000);
}
```

___

### `Registration`

**References**:
 - https://developer.apple.com/documentation/walletpasses/register_a_pass_for_update_notifications
 - https://developer.apple.com/documentation/walletpasses/unregister_a_pass_for_update_notifications

**Entrypoint**: `express-passkit-webservice/v1/registration.js`.

**Description**:

This middleware wraps both device registration and unregistration endpoints as they are coupled.

**Default exports**: `RegistrationRouter`

```ts
declare function RegistrationRouter(...);
export default RegistrationRouter;
```

**Middleware callbacks**:

- `onRegister` (_mandatory_)

```ts
onRegister(deviceLibraryIdentifier: string, passTypeIdentifier: string, serialNumber: string, pushToken: string): PromiseLike<boolean>;
```

- `onUnregister` (_mandatory_)

```ts
onUnregister(deviceLibraryIdentifier: string, passTypeIdentifier: string, serialNumber: string): PromiseLike<boolean>;
```

- `tokenVerifier` (_optional_)

Can be used to verify the token sent by Apple Wallet and that is available in a pass. If set, this function is called before both `onRegister` and `onUnregister`.

```ts
tokenVerifier?(token: string): PromiseLike<boolean>;
```

---

### `Update`

**References**:
 - https://developer.apple.com/documentation/walletpasses/send_an_updated_pass

**Entrypoint**: `express-passkit-webservice/v1/update.js`.

**Description**:

This middleware wraps the request for a Pass update made by Apple Wallet on two occasions:

 - Manual refresh by the user
 - Refresh by application following an APNS notification by your server and the `list` endpoint invocation (see below for the middleware).

**Default exports**: `UpdateRouter`

```ts
declare function UpdateRouter(...);
export default UpdateRouter;
```

**Middleware callbacks**:

- `onUpdateRequest` (_mandatory_)

Generate your pass when this callback is received.
You can use whatever system you want to generate a pass, but you might find [passkit-generator](https://github.com/alexandercerutti/passkit-generator) interesting for this.

Returning `undefined` will make the call to return `HTTP 304`, as per [Apple (legacy) documentation](https://web.archive.org/web/20221113111320/https://developer.apple.com/library/archive/documentation/PassKit/Reference/PassKit_WebService/WebService.html#//apple_ref/doc/uid/TP40011988). Otherwise, `HTTP 200` will be returned.

Returning something else, except `undefined` and `Uint8Array` will make the call to return `HTTP 500`.

```ts
onUpdateRequest(passTypeIdentifier: string, serialNumber: string): PromiseLike<Uint8Array | undefined>;
```

- `tokenVerifier` (_optional_)

Can be used to verify the token sent by Apple Wallet and that is available in a pass. If set, this function is called before both `onUpdateRequest`.

```ts
tokenVerifier?(token: string): PromiseLike<boolean>;
```

---

### `List`

**References**:
 - https://developer.apple.com/documentation/walletpasses/get_the_list_of_updatable_passes

**Entrypoint**: `express-passkit-webservice/v1/list.js`.

**Description**:

This middleware wraps the request for changed passes that Apple Wallet sends after receiving an APNS notification.
After the list of updated serial numbers is provided, Apple Wallet will use that information to perform a request per serial number to your `update` middleware.

**Default exports**: `ListRouter`

```ts
declare function ListRouter<LastUpdatedFormat = unknown>(...);
export default ListRouter;
```

**Middleware callbacks**:

- `onListRetrieve` (_mandatory_)

This endpoint is called with two parameters and a query string: `passesUpdatedSince`. This value is the value you sent in the previous `list` request (won't be provided, therefore, on the first request).

As the format is not enforced by Apple specifications, for Typescript `LastUpdatedFormat` is set to be `unknown` and can be specified in the middleware signature or casted when you use the function.

```ts
onListRetrieve(deviceLibraryIdentifier: string, passTypeIdentifier: string, filters: {
	passesUpdatedSince?: LastUpdatedFormat
}): PromiseLike<SerialNumbers | undefined>;
```

---

### `Log`

**References**:
 - https://developer.apple.com/documentation/walletpasses/log_a_message

**Entrypoint**: `express-passkit-webservice/v1/log.js`.

**Description**:

This middleware wraps the request Apple will perform in case of logs. Logs may contain records about failed requests (e.g. missing endpoints or bad status code).

**Default exports**: `LogRouter`

```ts
declare function LogRouter(...);
export default LogRouter;
```

**Middleware callbacks**:

- `onIncomingLogs` (_mandatory_)

```ts
onIncomingLogs(logs: string[]): void;
```