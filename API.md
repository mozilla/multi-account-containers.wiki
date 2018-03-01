Multi-Account Containers provides the possibility for other WebExtension to ask for assignments by using the `runtime.sendMessage` API.

The `contextualIdentities` permission is required to send messages.

The message that is sent must be an object with the following properties:

* `method` set to `getAssignment`
* `url` with the URL to check for assignment

The reply is a Promise that resolves to either `null` if no assignment was found or to an object with at least the following properties:

* `neverAsk`, boolean, `true` if the assignment was made permanent with "Remember my choice"
* `userContextId`, string, the `cookieStoreId` without the leading `firefox-container-`

If the `contextualIdentities` permission is missing, no `method` is given, the `method` is unknown or the `url` parameter is `undefined` for the `getAssignment` method the Promise will get rejected.

Example usage:

```js
browser.runtime.sendMessage('@testpilot-containers', {
  method: 'getAssignment',
  url: 'https://example.com'
}).then((assignment) => {
  // Use result
}).catch((error) => {
  // Something went wrong
});
```