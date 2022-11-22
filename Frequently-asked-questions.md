## Assign a bookmark to a container

**Warning: This workaround needs an add-on that is not actively monitored for security by Mozilla. Make sure you trust it before installing.**

1. Install [Open URL in Container](https://addons.mozilla.org/en-US/firefox/addon/open-url-in-container/) addon.
2. Open bookmark manager by clicking on Main menu > Bookmarks > Manage bookmarks
3. Create a new bookmark by clicking on Organize > Add bookmark...
4. Enter a name for the new bookmark (e.g. Containerize a Bookmark)
5. Enter the following code snippet in URL:
```
javascript:(function(c,u){c&&(c=c.trim())&&(u=prompt('URL?',location))&&(u=u.trim())&&prompt('Contained URL to copy and bookmark:','ext+container:name='+encodeURIComponent(c)+'&url='+encodeURIComponent(u))})(prompt('Container name?','Personal'))
```
6. Add the bookmark in a place where you can click on it like the Bookmarks toolbar (Ctrl + B). Note that you can't launch a bookmarklet by searching for it in the address bar.
7. Go to the site you want to run in a specific container.
8. Click the bookmarklet you created, pick the container name and copy the link.
9. Create or edit some existing bookmark to set it to this link.

## Keyboard shorcuts

### Modify extension shortcuts

1. Go to about:addons
1. Click on the gear button over the extension list in the top-right corner
1. Click "Manage Extension Shortcuts"

<-- TODO: Add Gif animation here -->

### Assign a container to a shortcut

1. Open Multi-Account Containers 
2. Click on the info button in the top-right corner
3. In the addon preferences, edit the "Keyboard Shortcuts" section

<-- TODO: Add Gif animation here -->