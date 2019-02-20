This guide will document how to run a pen test against moodytunes using [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)

## Download ZAP

[Download ZAP](https://github.com/zaproxy/zaproxy/wiki/Downloads) from their downloads index for the operating system you are executing ZAP against. Follow the guide on how to setup ZAP as a MITM with your browser, at the very least you'll need to configure your browser to go through the ZAP proxy (running on localhost:8080) and install the ZAP certificate.

NOTE: To avoid some false positives, you might need to set ZAP to run in single threaded mode. You can do this by going to `Tool > Options > Active Scan` and setting the `Concurrent scanning threads per host` value to 1 on the slider.

NOTE: If you're running ZAP against a local instance of moodytunes, you'll need to enable unsafe SSL/TLS renegotiation in the ZAP application. This is because we use a self-signed SSL certificate in local development which will cause ZAP to fail when connecting to the server unless this setting is enabled.

## Create ZAP Session

In order for ZAP to access the application, it will need a logged-in user session to use in the context of the scan. You can launch a browser through ZAP and log in with your test user through this browser. This should add the session cookies to ZAP under the HTTP Session cookies tab. You need to set this session as the active session in ZAP to use the session cookie in the scan context.

See this [StackOverflow question](https://stackoverflow.com/questions/31516420/adding-authentication-in-zap-tool-to-attack-a-url) for the steps needed to set the session context appropriately.

NOTE: You might need to add the session cookie name mtdj is using to set the session id. If for some reason ZAP is not properly the passing sessionid in the context, you might need to add the session cookie name defined in  the mtdj application config to ZAP's HTTP Session token definitons under `Tools > Options > HTTP Sessions > Default session tokens`

## Launch Scan

Once you've setup ZAP and created the context session, you can then launch a ZAP scan against your moodytunes instance. Navigate to the Quick Start tab in ZAP and enter the fully qualified domain name (protocol, hostname, and TLD) for the instance of moodytunes you are testing and hit the Attack button. This will start a ZAP spider scan of the instance being targeted to find URLs for the site, and then start an Active Scan of the found URLs. To configure ZAP to send attack traffic data, set the mode in ZAP to ATTACK Mode.

## Attacking API Endpoints

Note that this will test the front end site, and not hit any of the API endpoints for moodytunes. You'll need a separate attack scan for attacking the API endpoints. To accomplish this, follow these steps:

1) Make sure `csrftoken` is included in the session tokens ZAP includes with requests.

2) When manually crawling through the site, make sure to hit the API through the browser so ZAP picks up the endpoints for the API in the moodytunes site. You can do this by visiting the browse and playlist pages and generating playlists for each page. You'll also need to vote on some songs to pickup the vote endpoint for each method

3) Disable throttling in django-rest-framework by setting the following in your `local_personal` settings module:

```python
# Disable django-rest-framework throttling
REST_FRAMEWORK['DEFAULT_THROTTLE_CLASSES'] = []
REST_FRAMEWORK['DEFAULT_THROTTLE_RATES'] = []
```

4) Click the `tunes` endpoint under the moodytunes site and click Attack. This will launch a targeted attack against the backend endpoints