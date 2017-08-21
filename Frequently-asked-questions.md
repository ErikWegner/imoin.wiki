## How do I install the add-on?

**Firefox:** Visit the Add-On page https://addons.mozilla.org/de/firefox/addon/imoin/ with your Firefox browser and click the button "Add to Firefox".

**Chrome:** The process is described here: https://github.com/ErikWegner/imoin/releases/tag/WebExtensions_16.0.2

## How do I access the add-on configuration?

### How do I access the add-on configuration in Firefox?

1. Click on the menu button to expand the menu panel.
2. Click Add-ons. The Add-ons Manager page will open.
3. Click on "Settings" for the imoin Add-on.

### How do I access the add-on configuration in Chrome?

1. Visit chrome://extensions in your browser
2. Click "Options" for the imoin extension.

## How do I configure the add-on?

There are two ways to access the Icinga/Nagios backend. The old way works by directly querying cgi scripts. This works for some older Nagios versions and Icinga 1. Icinga 2 comes with an integrated API.

1. Select which backend to use (CGI or Icinga 2 API).
2. Select the URL to access the backend.
    For CGI, this may look like https://www.example.com/cgi-bin/
    For Icinga 2 API, this may look like https://www.example.com/api
3. The timer period sets the interval in minutes for updating the status information.
4. Username and password may be neccessary to access the backend.

## It does not work!

Open the configured URL in a browser.
For the CGI version, append `/status.cgi?jsonoutput` to the URL to check the settings.
For the API version, append `/api/v1/objects/hosts` to the URL to check the settings.

If you see valid JSON data, please report an [issue](../issues) here.