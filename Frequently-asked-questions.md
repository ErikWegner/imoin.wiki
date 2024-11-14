## How do I install the add-on?

See [[Installation]]

## How do I access the add-on configuration?

See [[Configuration]]

## It does not work!

### Check URL

Open the configured URL in a browser and append the following path parts:

Monitoring instance  | Path to append
-------------------- | --------------
CGI (Icinga 1.x)     | `/status.cgi?jsonoutput`
API (Icinga 2.x)     | `/v1/status`
Nagios Core (4.0.7+) | `/cgi-bin/statusjson.cgi`

If you see valid JSON data, please report an [issue](../issues) here.

If you use a self signed certificate, add it to the browser's trusted certificates.

### Check logs

### For Chrome browsers:

1. Open the _Manage extensions_ page from the application menu.
2. Enable _Developer mode_.
3. Find the imoin extension.
4. Open the _service worker_ inspection view.
5. Check the _Console_ tab for messages.