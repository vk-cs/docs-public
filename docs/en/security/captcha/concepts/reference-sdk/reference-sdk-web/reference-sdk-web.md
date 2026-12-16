# {heading(SDK reference for web applications)[id=captcha-concepts-reference-sdk-web]}

{include(/en/_includes/_translated_by_ai_en.md)}

## {heading(System requirements)[id=reference-sdk-web-requirements]}

{include(../../../../../_includes/_captcha-requirements.md)[tags=captcha-req-browser]}

## {heading(Mount the captcha)[id=reference-sdk-web-render]}

The `captchaWidget.render()` method mounts the captcha onto the page and starts the captcha service. If mounting is still in progress or the captcha has already been mounted, a repeated call to the method is rejected with the `already_initialized` error. Before the next mounting, call {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]}.

Example of a method call:

```typescript
await captchaWidget.render({
   link: captchaLink,
   lang: 'ru',
   invisible: true,
});
```

Method parameters:

[cols="3,2,5", options="header", width=100%]
|===
|Parameter
|Type
|Description

|`link` (required)
|`string`
|Link for launching the captcha widget, received in the `link` parameter in the response of the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method. Contains a session token and metadata:

- `domain` — domain where the captcha will be used;
- `session_token` — session token;
- `variant` — captcha display type (`block` or `popup`)

|`invisible` (optional)
|`boolean`
|Indicates an {linkto(../../about#captcha-about-types)[text=invisible captcha]}. Possible values:

- `true` — invisible captcha, the check runs in the background and is triggered by the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method;
- `false` — visible captcha

|`hideFailureScreens` (optional)
|`boolean`
|Flag for hiding the standard popup window with an error message when the invisible captcha check is unsuccessful. The parameter only works together with `invisible: true`. Possible values:

- `true` — when the check is unsuccessful, the window is not shown, and the reason code arrives in the rejection of the promise object of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method and in the `reason` field of the `captcha: check failed` event;
- `false` — when the check is unsuccessful, the user sees the standard popup window with an error message (by default).

The parameter is available in VK Капча SDK starting from version 2.1.0. For details, see the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section

|`container` (optional)
|`HTMLElement` \| `string`
|HTML element or CSS selector into which the captcha is embedded. If not specified, the captcha is displayed in a pop-up window over the page using the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method.

If the CSS selector does not find any elements, a pop-up window will be displayed instead of the embedded captcha. This is not an error

|`lang` (optional)
|`string`
|Language for localizing the captcha task and the data processing notice. If not specified, the browser language is used. If the browser language is not recognized by the service, the task language will be determined on the server, and the notice will be displayed in Russian. Possible values:

- `ru` — Russian;
- `be` — Belarusian;
- `de` — German;
- `en` — English;
- `es` — Spanish;
- `fr` — French;
- `kk` — Kazakh;
- `pl` — Polish;
- `tr` — Turkish;
- `uk` — Ukrainian;
- `uz` — Uzbek;
- `zh` — Chinese

|`scheme` (optional)
|`string`
|Color scheme of the captcha widget. Possible values:

- `light` — light;
- `dark` — dark.

By default, it matches the color scheme of the page or application where the captcha is integrated

|`notice` (optional)
|`object`
|Data processing notice settings. The notice is displayed only with `invisible: true`. The text and link in the notice cannot be changed, as it is a legal notice

|`notice`.`position` (optional)
|`string`
|Corner of the page where the notice is displayed. Possible values:

- `bottom-right` — bottom right (default);
- `bottom-left` — bottom left;
- `top-right` — top right;
- `top-left` — top left

|`notice`.`hidden` (optional)
|`boolean`
|Indicates whether the notice is hidden. Possible values:

- `true` — notice is hidden;
- `false` — notice is displayed (default).
If the data processing notice is hidden, add your own notice

|`notice`.`draggable` (optional)
|`boolean`
|Indicates whether the notice can be dragged along the edge of the screen. The chosen position is remembered for this domain. Possible values:

- `true` — dragging is allowed;
- `false` — dragging is not allowed (default)

|`slowLoadAfter` (optional)
|`number`
|Time in milliseconds after which an event is sent that the captcha widget has not yet loaded. The default value is `10000`. After this time, VK Капча SDK sends the `captcha: load slow` event. Sending the event does not interrupt the captcha loading
|===

The method returns a promise object with captcha readiness:

```console
promise resolve
promise reject <ERROR>
```

Error codes:

[cols="3,7", options="header", width=100%]
|===
|Code
|Reason

|`invalid_link`
|Invalid link for launching the captcha widget

|`mount_failed`
|Failed to mount the captcha onto the page

|`already_initialized`
|Mounting the captcha on this widget instance is still in progress, or the captcha has already been mounted. After {linkto(#reference-sdk-web-close)[text=captchaWidget.close()]}, call {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} before calling the method again

|`failed`
|The captcha service reported an error

|`close`
|The user closed the captcha

|`destroyed`
|The captcha was removed from the page by the {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} method
|===

## {heading(Run the user check)[id=reference-sdk-web-execute]}

The `captchaWidget.execute()` method:

- starts the user check;
- displays a pop-up window with the captcha, if this is set by the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method;
- returns a token of successful captcha completion to pass to the backend.

Usually, the method is triggered in response to a user's target action, such as submitting a form, but it can also be called by a backend response that initiated the captcha.

After a successful check, a repeated call to the method is rejected with the `already_checked` error. To run the next check on the same page load:

- call {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]};
- mount the captcha again with the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method using a new link from the response of the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method.

The procedure for handling an unsuccessful invisible captcha check with the hidden window is described in the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section.

Example of a method call:

```typescript
const successToken = await captchaWidget.execute();
```

Parameters of the `captchaWidget.execute()` method:

[cols="3,2,5", options="header", width=100%]
|===
|Parameter
|Type
|Description

|`timeout` (optional)
|`number`
|Timeout for waiting for a response from the captcha service in milliseconds. The default value is `10000`.

The countdown starts from the moment the method is called. If the captcha is still loading, the loading wait time is included in the timeout.

When the timeout expires, the promise object is rejected with the `timeout` error, but the captcha remains on the page: the next call to the `captchaWidget.execute()` method will be sent to the captcha service as soon as the captcha loads.

If the captcha expands into a visible task, the timeout is removed, and the user solves the task without a time limit
|===

The method returns a promise object with the check result:

```console
promise resolve <CAPTCHA_COMPLETION_TOKEN>
promise reject <ERROR>
```

Here:

- `<CAPTCHA_COMPLETION_TOKEN>` — token of successful captcha completion, if the user passed the captcha;
- `<ERROR>` — error code.

Error codes:

[cols="3,7", options="header", width=100%]
|===
|Code
|Reason

|`not_initialized`
|The {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method was not called or ended with an error

|`not_passed`
|The user did not interact with the captcha

|`timeout`
|The check response did not arrive within the allotted time

|`token_expired`
|The token has expired

|`failed`
|The check failed or a captcha widget error occurred

|`limit_reached`
|The background check of the invisible captcha was unsuccessful: the attempt limit has been reached.

The code is returned only if the `hideFailureScreens` parameter is enabled in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. For details, see the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section

|`server_error`
|The background check of the invisible captcha was unsuccessful: the captcha service returned an error while performing the check.

The code is returned only if the `hideFailureScreens` parameter is enabled in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. For details, see the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section

|`blocked`
|The background check of the invisible captcha was unsuccessful: the service did not recognize the user as human and did not offer a visible task.

The code is returned only if the `hideFailureScreens` parameter is enabled in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. For details, see the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section

|`already_checked`
|The check has already been passed

|`close`
|The user closed the captcha

|`destroyed`
|The captcha was removed from the page by the {linkto(#reference-sdk-web-destroy)[text=captchaWidget.destroy()]} method
|===

## {heading(Subscribe to events)[id=reference-sdk-web-events-on]}

The `captchaWidget.on()` method is used to subscribe to events. Event names are available as properties of the `CaptchaPublicEvents` object.

Example of a method call:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.on(CaptchaPublicEvents.SUCCESS, () => setCanSubmit(true));
```

Events you can subscribe to:

[cols="3,2,5", options="header", width=100%]
|===
|Event
|Data
|When it is sent

|`captcha: success`
|`{ token }`
|Check passed. For the embedded checkbox — at the moment the checkbox is clicked

|`captcha: challenge visible`
|![](../../../../../assets/no.svg "inline")
|The invisible check expanded into a visible task

|`captcha: challenge hidden`
|![](../../../../../assets/no.svg "inline")
|The visible task is collapsed

|`captcha: check failed`
|`{ reason }`
|The background check of the invisible captcha was unsuccessful, and the standard popup window with an error message is not shown. The event is sent only if the `hideFailureScreens` parameter is enabled in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. The `reason` field contains the same code with which the promise object of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method was rejected

|`captcha: token expired`
|![](../../../../../assets/no.svg "inline")
|The token has expired, sending it to the backend is no longer meaningful

|`captcha: load slow`
|`{ slowLoadAfter }`
|Loading the captcha widget takes longer than the `slowLoadAfter` threshold specified in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. This is not an error, the captcha continues loading
|===

{note:warn}
Subscribe to events before calling the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method, otherwise early events will be lost.
{/note}

When using the deprecated {linkto(#reference-sdk-web-show)[text=captchaWidget.show()]} method, events are not sent. The result comes only as a promise object of the method.

## {heading(Unsubscribe from events)[id=reference-sdk-web-events-off]}

To unsubscribe from events, use the `captchaWidget.off()` method.

Example of a method call:

```typescript
import { CaptchaPublicEvents } from '@vkid/captcha';

captchaWidget.off(CaptchaPublicEvents.SUCCESS, onSuccess);
```

{note:warn}
Pass the same handler function as in the {linkto(#reference-sdk-web-events-on)[text=captchaWidget.on()]} method. Without it, the subscription is not canceled.
{/note}

## {heading(Handle an unsuccessful invisible captcha check)[id=reference-sdk-web-hide-failure-screens]}

By default, when the background check of the invisible captcha is unsuccessful, the user sees the standard popup window with an error message. To show your own message instead or apply your own handling scenario, enable the `hideFailureScreens` parameter in the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method together with `invisible: true`.

When the parameter is enabled, the standard popup window is hidden in the three cases listed in the table below. The window is not hidden if the service requests a visible task. If the window is hidden, the promise object of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method is rejected with a string code, and VK Капча SDK sends the `captcha: check failed` event with the same code in the `reason` field.

Error codes:

[cols="3,7", options="header", width=100%]
|===
|Code
|Reason

|`limit_reached`
|The attempt limit has been reached

|`server_error`
|The captcha service returned an error while performing the check

|`blocked`
|The service did not recognize the user as human and did not offer a visible task
|===

In TypeScript, instead of string codes, you can use the `CaptchaCheckFailureReason` enum, and instead of the event name — `CaptchaPublicEvents.CHECK_FAILED`.

If the check is passed, the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method returns a token. If the service requests a visible task, VK Капча SDK opens it and sends the `captcha: challenge visible` event without data, and the promise object continues to wait for the task result. When the parameter is disabled and in visible modes, the previous behavior applies.

An unsuccessful check can be handled in two ways: through the rejection of the promise object of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method or through the `captcha: check failed` event.

In both cases, VK Капча SDK calls the `Object.values` method. In browsers without this method, such as Google Chrome versions 52 and 53, connect a polyfill before {linkto(../../../instructions/connect-web/connect-web-install#captcha-connect-web-install)[text=loading VK Капча SDK]}.

Example of handling through the rejection of the promise object of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method:

```typescript
import { CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
let disposed = false;
let ready = false;
let submitting = false;

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed) {
                showCaptchaFailure(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaFailure(reason);
    }
}
```

Here:

- The submit handler is connected before calling {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Until the captcha is ready or if mounting ended with an error, form submission is canceled.
- `showCaptchaFailure()` and `submitForm()` are functions of your application. `showCaptchaFailure()` shows mounting and check errors.
- `form` is the application's HTML form.
- `link` is the captcha launch link received from the backend.
- `submitForm()` returns a promise object that completes after the form is submitted and possible errors are handled.
- The `ready` flag prevents the form from being submitted until the captcha is mounted.
- The `submitting` flag prevents the form from being submitted again while the check or the form submission is in progress.
- The `disposeCaptcha()` function removes the submit handler and deletes the widget. The `disposed` flag prevents an error from being shown or a token from being submitted if the result arrives after it is called.
- The `catch` handler receives all rejections of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method: the three unsuccessful check codes and the other error codes, such as `timeout`.

Example of handling through the `captcha: check failed` event:

```typescript
import { CaptchaCheckFailureReason, CaptchaPublicEvents, CaptchaWidget } from '@vkid/captcha';

const captchaWidget = new CaptchaWidget();
const failureReasons = new Set<unknown>([
    CaptchaCheckFailureReason.LIMIT_REACHED,
    CaptchaCheckFailureReason.SERVER_ERROR,
    CaptchaCheckFailureReason.BLOCKED,
]);

let disposed = false;
let ready = false;
let submitting = false;

captchaWidget.on(CaptchaPublicEvents.CHECK_FAILED,
    ({ reason }: { reason: CaptchaCheckFailureReason }) => {
        if (!disposed) {
            showCaptchaFailure(reason);
        }
    }
);

async function onSubmit(event: Event) {
    event.preventDefault();
    if (!ready || submitting) {
        return;
    }
    submitting = true;
    try {
        const token = await captchaWidget.execute().catch((reason: unknown) => {
            if (!disposed && !failureReasons.has(reason)) {
                showCaptchaError(reason);
            }
        });
        if (!disposed && token !== undefined) {
            await submitForm(token);
        }
    } finally {
        submitting = false;
    }
}

form.addEventListener('submit', onSubmit);

function disposeCaptcha() {
    disposed = true;
    form.removeEventListener('submit', onSubmit);
    captchaWidget.destroy();
}

try {
    await captchaWidget.render({ link, invisible: true, hideFailureScreens: true });
    ready = true;
} catch (reason) {
    if (!disposed) {
        showCaptchaError(reason);
    }
}
```

Here:

- The submit handler is connected before calling {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}. Until the captcha is ready or if mounting ended with an error, form submission is canceled.
- `showCaptchaFailure()`, `submitForm()`, and `showCaptchaError()` are functions of your application.
- `form` is the application's HTML form.
- `link` is the captcha launch link received from the backend.
- `failureReasons` lists the three unsuccessful check codes as values of the `CaptchaCheckFailureReason` enum.
- The `ready`, `submitting`, and `disposed` flags and the `disposeCaptcha()` function work the same way as in the first example.
- When the check is unsuccessful, the promise object is rejected, but the message is shown by the event subscription. Without handling the promise object rejection, the browser will report an `unhandledrejection` error. Mounting errors and the other errors of the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method are shown by `showCaptchaError()`.
- The `failureReasons` filter is needed so that the message is not shown twice: for the three unsuccessful check codes, it is shown by the event subscription, and `catch` skips these codes.


After an unsuccessful check, a repeated call to the {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} method on the same page load returns the same code, and the `captcha: check failed` event arrives again. No new check request is sent. To give the user another attempt, get a fresh link from the backend using the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method and call `disposeCaptcha()` from the example. Then create a new widget and mount it on the same form, repeating the example with the new link. There is no need to reload the page.

## {heading(Hide the captcha)[id=reference-sdk-web-hide-popup]}

The `captchaWidget.hidePopup()` method hides the captcha widget without interrupting the check. The service continues to run, and the widget can be shown again instantly. The method returns nothing in the response.

Example of a method call:

```typescript
captchaWidget.hidePopup();
```

## {heading(Show the captcha)[id=reference-sdk-web-show-popup]}

The `captchaWidget.showPopup()` method returns the captcha widget to the screen. The completion and state of the check are not reset. The method returns nothing in the response.

VK Капча SDK calls this method automatically when an invisible check transitions to a visible task.

Example of a method call:

```typescript
captchaWidget.showPopup();
```

## {heading(Close the captcha)[id=reference-sdk-web-close]}

The `captchaWidget.close()` method closes the captcha widget. The method returns nothing in the response.

Example of a method call:

```typescript
captchaWidget.close();
```

## {heading(Remove the captcha from the page)[id=reference-sdk-web-destroy]}

The `captchaWidget.destroy()` method removes the captcha from the page and returns the widget to its initial state: after it, the next captcha can be mounted on the same page load using the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method. The method returns nothing in the response.

The method is needed for single-page applications (SPA, Single Page Application), where screens change without a page reload. In this case, the captcha is tied to the screen lifecycle: when the screen appears, the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} method is called; when leaving the screen, the form submit handler is removed if you added one, and `captchaWidget.destroy()` is called. If you use the examples from the {linkto(#reference-sdk-web-hide-failure-screens)[text=%text]} section, it is enough to call `disposeCaptcha()` when leaving the screen. Each screen has its own captcha session and its own link. If you call {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} on the same widget instance while mounting is still in progress or the captcha has already been mounted, the promise object is rejected with the `already_initialized` error.

Each screen needs its own instance of `CaptchaWidget`. Only one captcha instance should be running on the page at a time. When switching between screens, first call `captchaWidget.destroy()` on the current instance, then create and mount a new one.

For the next captcha, we recommend getting a fresh link from the backend using the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method. Request the link in the same code that calls {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} on the next screen.

Handle the rejection of the promise object with the `destroyed` error. The `captchaWidget.destroy()` method rejects unfinished promise objects of the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} and {linkto(#reference-sdk-web-execute)[text=captchaWidget.execute()]} methods with the `destroyed` error. In React StrictMode, the effect is executed twice in development mode, so the first call to {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} is always rejected — in the console, it looks like an unhandled promise rejection.

Before calling {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]}, check that the screen is still active. Between requesting the link and the backend response, the user may leave the screen. A `captchaWidget.destroy()` called after that will do nothing, because the captcha has not yet been mounted, and the {linkto(#reference-sdk-web-render)[text=captchaWidget.render()]} called next will mount it on the abandoned screen.

VK Капча SDK does not send any events about captcha removal.

Example of a method call:

```typescript
let captchaWidget: CaptchaWidget | undefined;
let isScreenActive = false;

// Screen appeared. In React — the effect of the component containing the captcha
async function mountCaptcha() {
    isScreenActive = true;
    captchaWidget = new CaptchaWidget();
    captchaWidget.on(CaptchaPublicEvents.SUCCESS, onSuccess);
    const { link } = await api.post('/api/captcha/session', { client });
    // The user may have left the screen while the backend was responding
    if (!isScreenActive) {
        return;
    }
    // Leaving the screen before loading rejects the promise object with the destroyed code
    await captchaWidget.render({ link, lang: 'ru', invisible: true }).catch(handleRenderError);
}

// Leaving the screen. In React — the cleanup function of the same effect
function unmountCaptcha() {
    isScreenActive = false;
    captchaWidget?.destroy();
}
```

## {heading(Display the captcha)[id=reference-sdk-web-show]}

The `captchaWidget.show()` method displays the captcha widget to the user in a web application and is used in cases where the backend decides whether a user check is necessary. The captcha widget is displayed in a pop-up window (`iframe`).

Method parameters:

[cols="3,2,5", options="header", width=100%]
|===
|Parameter
|Type
|Description

|`container` (required)
|`HTMLElement`
|HTML element in which to display the captcha widget

|`view` (required)
|`string`
|Captcha type. Possible values:

- `popup` — pop-up window;
- `block` — block

|`link` (optional)
|`string`
|Link for launching the captcha widget, received in the `link` parameter in the response of the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method.

Replaces the deprecated `iframeSrc` parameter. One of the two parameters must be specified.

|`iframeSrc` (optional)
|`string`
|Deprecated parameter, kept for compatibility. The new parameter is `link`. One of the two parameters must be specified.

Link for launching the widget in your application's frontend, received in the `link` parameter in the response of the {linkto(../../../../../tools-for-using-services/api/api-spec/captcha-api#api-spec-captcha)[text=GET /captchaNotRobot.createSession]} method. Contains a session token and metadata:

- `domain` — domain where the captcha will be used;
- `session_token` — session token;
- `variant` — captcha display type (`block` or `popup`)

|`captchaType` (optional)
|`string`
|Captcha type. Possible value — `type_1` (default)

|`autofocus` (optional)
|`boolean`
|Indicates captcha autofocus. Used only for the `block` value in the `view` argument. Possible values:

- `true` — autofocus is enabled (default). The focus on the page will be moved to the web element with the captcha.
- `false` — autofocus is disabled. The focus on the page will remain where it was before the web element with the captcha appeared

|`scheme` (optional)
|`string`
|Color scheme of the captcha widget. Possible values:

- `light` — light;
- `dark` — dark.

By default, it matches the color scheme of the page or application where the captcha is integrated

|`lang` (optional)
|`string`
|Localization language. If not specified, the value will be determined on the server. Possible values:

- `ru` — Russian;
- `be` — Belarusian;
- `de` — German;
- `en` — English;
- `es` — Spanish;
- `fr` — French;
- `kk` — Kazakh;
- `pl` — Polish;
- `tr` — Turkish;
- `uk` — Ukrainian;
- `uz` — Uzbek;
- `zh` — Chinese

|`onClose` (optional)
|`() => void`
|Callback notification about the captcha closing
|===

The method returns a promise object with the captcha completion result:

```console
promise resolve <CAPTCHA_COMPLETION_TOKEN>
promise reject <ERROR>
```

Here:

- `<CAPTCHA_COMPLETION_TOKEN>` — token of successful captcha completion, if the user passed the captcha;
- `<ERROR>` — the `close` error, if the user closed the captcha window.
