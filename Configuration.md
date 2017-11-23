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
   * For CGI, this may look like https://www.example.com/cgi-bin/
   * For Icinga 2 API ([setup instructions](https://www.icinga.com/docs/icinga2/latest/doc/12-icinga2-api/)), this may look like https://www.example.com/api or https://icinga:5665 (without a slash at the end). To test the correct value, copy the path to a browser address bar, add _/v1/status_ and it should open the status response.
3. The timer period sets the interval in minutes for updating the status information.
4. Username and password may be neccessary to access the backend.