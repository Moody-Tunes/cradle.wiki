This guide will document how to run a pen test against moodytunes using [OWASP ZAP](https://www.owasp.org/index.php/OWASP_Zed_Attack_Proxy_Project)

Advise you run the scan against a fresh instance of mtdj to ensure consistency. You can destroy and recreate your virtual machine to ensure that you're executing the scan against a virgin machine to test against.

Make sure to set DEBUG to False when running the application for pentesting, having debug mode turned on will report stack traces on SuspiciousOperation exceptions and cause ZAP to flag this as Information Leakage (and rightly so!) Having debug mode off will just return a generic 400 page.

## Download ZAP

[Download ZAP](https://github.com/zaproxy/zaproxy/wiki/Downloads) from their downloads index for the operating system you have running on your attacking machines. Follow the guide on how to setup ZAP as a MITM with your browser, you'll need to configure your network to go through the ZAP proxy (running on localhost:8080) and install the ZAP SSL certificate on your machine.

NOTE: To avoid some false positives or if the load on your machine is too high during the ZAP scan, you might need to set ZAP to run in single threaded mode. You can do this by going to `Tool > Options > Active Scan` and setting the `Concurrent scanning threads per host` value to 1 on the slider.

NOTE: If you're running ZAP against a local instance of moodytunes, you'll need to enable unsafe SSL/TLS renegotiation in the ZAP application. This is because we use a self-signed SSL certificate in local development which will cause ZAP to fail when connecting to the server unless this setting is enabled. You can find this setting in `Tools > Options > Certificate > Enable unsafe SSL/TLS renogation`. Make sure this checkbox is enabled.

## Create ZAP Session

In order for ZAP to access the application, it will need a logged-in user session to use in the context of the scan. This will ensure ZAP has a session it can use during its scan to view pages that require a logged in user to access. To do this you will need to configure the session ZAP is using for its scan.

First, launch a browser through ZAP by clicking on the Browser button in the Quick Start window. Navigate to the moodytunes instance you're testing in the ZAP browser browser and you should see the traffic being captures by ZAP in the History tab. If you don't see any History you need to forward your browse traffic through the ZAP localhost proxy from Step 1. If you get a certificate error, you need to enable unsafe SSL/TLS renrgation from Step 1.

Once you see the login page, you need to log into the site with your test user. Then you can set the active session for the scan by setting the site session as the active one in ZAP. To do this, open the HTTP Sessions tab in ZAP by clicking `View > HTTP Sessions Tab`, select moodytunes.vm from the sites list, and enable the generated session by right clicking the session and clicking `Active` from the dropdown.

NOTE: If for some reason ZAP is not properly passing the sessionid in the context, you might need to add the session cookie name defined in  the mtdj application config to ZAP's HTTP Session token definitons under `Tools > Options > HTTP Sessions > Default session tokens`.

NOTE: ZAP will spider the site to find URLs to attack. This will find most pages for the site, but any that do now have a link from a publicly accessible page will not be picked up by ZAP. You'll have to navigate to them manually to register them with ZAP.

## Launch Scan

Once you've setup ZAP and created the context session, you can then launch a ZAP scan against your moodytunes instance. Navigate to the Quick Start tab in ZAP and enter the fully qualified domain name (protocol, hostname, and TLD) for the instance of moodytunes you are testing and hit the Attack button. This will start a ZAP spider scan of the instance being targeted to find URLs for the site, and then start an Active Scan of the found URLs. To configure ZAP to send attack traffic data, set the mode in ZAP to ATTACK Mode.

## Attacking API Endpoints

Note that this will only test the client side application, and not hit any of the API endpoints for the moodytunes backend. You'll need a separate attack scan for attacking the API endpoints. To accomplish this, follow these steps:

1) Make sure `csrftoken` is included in the session tokens ZAP includes with requests.

2) Setup the ZAP session as normal. When manually crawling through the site, make sure to hit the API through the browser so ZAP picks up the endpoints for the API in the moodytunes site. You can do this by visiting the browse and playlist pages and generating playlists for each page. You'll also need to vote on some songs to pickup the vote endpoint.

3) Disable throttling in django-rest-framework by setting the following settings (doing this locally is the easiest, as we can override the settings in local_personal.py):

```python
# Disable django-rest-framework throttling
REST_FRAMEWORK['DEFAULT_THROTTLE_CLASSES'] = []
REST_FRAMEWORK['DEFAULT_THROTTLE_RATES'] = []
```

4) Click the `tunes` endpoint under the moodytunes site and click Attack. This will launch a targeted attack against the backend endpoints