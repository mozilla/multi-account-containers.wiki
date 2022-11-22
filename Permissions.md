<!-- TODO: Add an indicator for the permissions that aren't asking the user their explicit consent -->



## Permission

This page explains what permissions Multi-Account Containers asks upon installation and why it needs them.

### Access your data for all websites

Required to provide the feature that enables automatic reopening of websites in target containers by selecting "Always open in" in the toolbar popup. In order to do that, it is necessary to be able to intercept and potentially cancel every request inside the browser. This is the [all_urls](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/Match_patterns#%3Call_urls%3E) permission in combination with the [webRequest and webRequestBlocking](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/webRequest) permissions.

### Access browsing history

Required to remove entries from the history generated from Multi-Account Containers when showing the Confirm Page - which lets you decide in which container you want the website to open in if the website is assigned using "Always open in". This is the [history](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/history) permission.

### Access browser tabs

Required to access the tabs URL, which is also needed to provide automatic reopening of websites in the correct target container in cases where the currently loaded URL in the tab is relevant to decide whether to stay in a container or open a new one. This is the [tabs](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/tabs) permission.

### Monitor extension usage and manage themes

Required to provide [interoperability with other container Add-ons](https://github.com/mozilla/multi-account-containers/wiki/API) by checking if they have the required permissions. This is the [management](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/management) permission.

More required and used permissions included in the Add-on that don't show up as special text when installing the Add-on are:

## [contextMenus](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/contextMenus)

Required to add entries to context menu entry when right clicking.

## [contextualIdentities](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/contextualIdentities)

Required to use the container feature itself, which is natively available in Firefox with this permission.

## [cookies](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/cookies)

Required to [manage tabs based on the "cookieStoreId"](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/tabs/query), which is the internal way of handling tabs in combination with the container feature.

## [storage](https://developer.mozilla.org/en-US/Add-ons/WebExtensions/API/storage)

Required to store and read preferences/options and data needed to provide functionality.

## Optional permissions:

### Control browser proxy settings

Required to configure custom proxy settings per container.

### Exchange messages with programs other than Firefox

Required to interact with the Mozilla VPN client if installed. This allows having custom VPN locations per container. The communication happens via [native messaging API](https://developer.mozilla.org/en-US/docs/Mozilla/Add-ons/WebExtensions/Native_messaging).

### Read and modify bookmarks

This allows you to open a bookmark or folder of bookmarks in a Container.

## More informations 

[You can find tips for assessing the safety of an extension here](https://support.mozilla.org/en-US/kb/tips-assessing-safety-extension) and [more general explanation about permission requests here](https://support.mozilla.org/en-US/kb/permission-request-messages-firefox-extensions).