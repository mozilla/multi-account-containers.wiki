1. Go to about:profiles
2. open the root directory of the current profile
3. The following files are used by the extension:

    a. `[root-directory]/containers.json` - used by the browser to store the containers available, their names, icons and colors.

    b. `[root-directory]/browser-extension-data/@testpilot-containers/storage` - used by the web extension to store assigned containers, also what versions the user opened the container on to show "new" content.

    c. The following may also exist: `[root-directory]/jetpack/@testpilot-containers/simple-storage` - this is the legacy storage of the extension and used to remember what preferences the user had to clean up when the user uninstalls the extension. This in 57 is no longer needed and removing container addons will remove all containers when there are none left.